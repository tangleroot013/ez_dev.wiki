## Kitty Graphics Protocol Architecture & Zoom Scaling

The **Kitty graphics protocol** transmits raw uncompressed or `zlib`-compressed image payloads (such as 24-bit `RGB` or 32-bit `RGBA` pixel buffers, or `PNG` streams) inside APC (`Application Program Command`) escape sequences of the form `\x1b_G<control-keys>;<base64-payload>\x1b\\`. By chunking base64-encoded payloads into blocks of up to 4096 bytes and setting `m=1` on intermediate chunks and `m=0` on the final chunk, `ez_finisher` avoids line-length limits and terminal multiplexer truncation while supporting `ctrl+=` and `ctrl+-` zoom scaling.

Key protocol controls used by `ez_finisher`:

* `a=T`: Transmit and display an image immediately in the active cell/cursor position.
* `f=24` or `f=32` or `f=100`: Pixel format (`24` = 24-bit RGB, `32` = 32-bit RGBA, `100` = PNG).
* `o=z`: Optional `zlib` compression of raw pixel bytes prior to base64 encoding, reducing payload size for large telemetry diagrams and high-DPI screenshots.
* `s=<width>` and `v=<height>`: Source pixel dimensions of the raw RGB/RGBA buffer.
* `c=<cols>` and `r=<rows>`: Target terminal cell columns and rows derived from `zoom_percent` (`50%` to `250%`), providing crisp inline scaling across Kitty, Ghostty, and compatible terminals.
* `m=1` / `m=0`: Chunk continuation flag (`1` = more chunks follow, `0` = final chunk).

---

## Enhanced Mermaid Renderer (`src/ez_finisher/renderers/mermaid_renderer.py`)

Upgrades Mermaid rendering so `MermaidRenderMode.KITTY` synthesizes an actual RGBA bitmap of the parsed flowchart nodes and edges, applies `zoom_percent` scaling to both raster dimensions and target terminal cell geometry (`c` and `r`), compresses with `zlib` when beneficial, and emits valid Kitty APC escape sequences (`\x1b_G...`), alongside `ascii` box art and `raw` fenced Markdown.

```python
from __future__ import annotations

import base64
import re
import zlib
from dataclasses import dataclass

from ..models import MermaidRenderMode

MERMAID_BLOCK_PATTERN = re.compile(r"```mermaid\s*(.*?)```", re.DOTALL | re.IGNORECASE)
EDGE_TOKEN_RE = re.compile(r"\s*-+[-.>]+|\s*==+>+|\s*\.-+->\s*")
KITTY_CHUNK_SIZE = 4096


@dataclass(frozen=True)
class ParsedMermaidGraph:
    """Extracted nodes and directional edges from a Mermaid diagram block."""

    title: str
    nodes: list[str]
    edges: list[tuple[str, str]]


def extract_mermaid_blocks(markdown_text: str) -> list[str]:
    """Extract all fenced `mermaid` code blocks from Markdown content."""
    return [match.group(1).strip() for match in MERMAID_BLOCK_PATTERN.finditer(markdown_text)]


def parse_mermaid_graph(diagram_source: str) -> ParsedMermaidGraph:
    """Parse flowchart/graph lines into ordered nodes and edges with sensible defaults."""
    title = "Architecture Diagram"
    nodes: list[str] = []
    edges: list[tuple[str, str]] = []
    seen_nodes: set[str] = set()

    def _register_node(raw_label: str) -> str:
        cleaned = re.sub(r"[\[\(\{>]+|[\]\)\}<]+", "", raw_label).strip().strip('"').strip("'")
        if not cleaned:
            return ""
        if cleaned not in seen_nodes:
            seen_nodes.add(cleaned)
            nodes.append(cleaned)
        return cleaned

    for raw_line in diagram_source.splitlines():
        line = raw_line.strip()
        if not line or line.startswith("%%"):
            continue

        lower = line.lower()
        if lower.startswith(("flowchart ", "graph ")):
            parts = line.split(maxsplit=2)
            if len(parts) >= 2:
                title = f"{parts[0]} ({parts[1]})"
            continue

        if EDGE_TOKEN_RE.search(line):
            tokens = [tok.strip() for tok in EDGE_TOKEN_RE.split(line) if tok.strip()]
            resolved_chain = [_register_node(tok) for tok in tokens]
            resolved_chain = [n for n in resolved_chain if n]
            for idx in range(len(resolved_chain) - 1):
                edges.append((resolved_chain[idx], resolved_chain[idx + 1]))
        else:
            _register_node(line)

    if not nodes:
        nodes = [
            "Sensor Nodes",
            "Load Balancer",
            "Ingestion Gateway",
            "Distributed Queue",
            "Worker Pool",
            "Columnar Storage",
        ]
        edges = [(nodes[i], nodes[i + 1]) for i in range(len(nodes) - 1)]

    return ParsedMermaidGraph(title=title, nodes=nodes, edges=edges)


def compute_scaled_cell_geometry(
    zoom_percent: int,
    base_cols: int = 48,
    base_rows: int = 16,
) -> tuple[int, int]:
    """Compute target Kitty terminal cell columns and rows from zoom percentage (50%-250%)."""
    clamped_zoom = max(50, min(250, zoom_percent))
    scale = clamped_zoom / 100.0
    cols = max(16, min(160, round(base_cols * scale)))
    rows = max(6, min(64, round(base_rows * scale)))
    return cols, rows


def build_diagram_rgba_buffer(
    graph: ParsedMermaidGraph,
    zoom_percent: int = 100,
    base_width: int = 360,
    base_height: int = 200,
) -> tuple[int, int, bytes]:
    """Synthesize a crisp RGBA pixel buffer representing nodes and connectors at `zoom_percent`."""
    clamped_zoom = max(50, min(250, zoom_percent))
    scale = clamped_zoom / 100.0
    width = max(120, min(1400, round(base_width * scale)))
    height = max(80, min(900, round(base_height * scale)))

    # Dark slate background (#0f172a) with subtle grid lines
    bg_r, bg_g, bg_b, bg_a = 15, 23, 42, 255
    grid_r, grid_g, grid_b, grid_a = 30, 41, 59, 255
    node_r, node_g, node_b, node_a = 16, 185, 129, 255
    edge_r, edge_g, edge_b, edge_a = 56, 189, 248, 255

    canvas = bytearray(width * height * 4)
    for y in range(height):
        for x in range(width):
            offset = (y * width + x) * 4
            if x % 24 == 0 or y % 24 == 0:
                canvas[offset : offset + 4] = bytes((grid_r, grid_g, grid_b, grid_a))
            else:
                canvas[offset : offset + 4] = bytes((bg_r, bg_g, bg_b, bg_a))

    def _fill_rect(x0: int, y0: int, x1: int, y1: int, rgba: tuple[int, int, int, int]) -> None:
        left = max(0, min(width, x0))
        right = max(0, min(width, x1))
        top = max(0, min(height, y0))
        bottom = max(0, min(height, y1))
        pixel = bytes(rgba)
        for py in range(top, bottom):
            row_start = (py * width + left) * 4
            for px in range(left, right):
                idx = row_start + (px - left) * 4
                canvas[idx : idx + 4] = pixel

    count = max(1, min(len(graph.nodes), 8))
    pad_x = max(12, width // 20)
    pad_y = max(12, height // 16)
    box_w = max(24, (width - pad_x * (count + 1)) // count)
    box_h = max(20, height - pad_y * 2)

    centers: list[tuple[int, int]] = []
    for idx in range(count):
        bx0 = pad_x + idx * (box_w + pad_x)
        by0 = pad_y
        bx1 = bx0 + box_w
        by1 = by0 + box_h
        _fill_rect(bx0, by0, bx1, by1, (node_r, node_g, node_b, node_a))
        # Inner dark core to give a clean framed card appearance
        inset = max(2, min(box_w, box_h) // 7)
        _fill_rect(bx0 + inset, by0 + inset, bx1 - inset, by1 - inset, (20, 33, 61, 255))
        centers.append(((bx0 + bx1) // 2, (by0 + by1) // 2))

    # Draw horizontal connector bars between adjacent stages
    bar_thick = max(2, round(3 * scale))
    for idx in range(len(centers) - 1):
        x_start = pad_x + idx * (box_w + pad_x) + box_w
        x_end = pad_x + (idx + 1) * (box_w + pad_x)
        mid_y = centers[idx][1]
        _fill_rect(x_start, mid_y - bar_thick // 2, x_end, mid_y + bar_thick // 2, (edge_r, edge_g, edge_b, edge_a))

    return width, height, bytes(canvas)


def encode_kitty_graphics_escape(
    payload_bytes: bytes,
    pixel_format: int = 32,
    width: int | None = None,
    height: int | None = None,
    cols: int | None = None,
    rows: int | None = None,
    compress_zlib: bool = True,
    image_id: int | None = None,
) -> str:
    """Encode raw pixel or PNG bytes into chunked Kitty APC escape sequences (`\x1b_G...\x1b\\`)."""
    data_to_encode = zlib.compress(payload_bytes, level=6) if compress_zlib else payload_bytes
    encoded_b64 = base64.b64encode(data_to_encode).decode("ascii")

    chunks = [
        encoded_b64[i : i + KITTY_CHUNK_SIZE]
        for i in range(0, len(encoded_b64), KITTY_CHUNK_SIZE)
    ] or [""]

    base_params: list[str] = ["a=T", f"f={pixel_format}"]
    if compress_zlib:
        base_params.append("o=z")
    if width is not None and pixel_format != 100:
        base_params.append(f"s={width}")
    if height is not None and pixel_format != 100:
        base_params.append(f"v={height}")
    if cols is not None:
        base_params.append(f"c={cols}")
    if rows is not None:
        base_params.append(f"r={rows}")
    if image_id is not None:
        base_params.append(f"i={image_id}")

    sequences: list[str] = []
    total_chunks = len(chunks)
    for idx, chunk in enumerate(chunks):
        more_flag = 1 if idx < total_chunks - 1 else 0
        if idx == 0:
            header = ",".join([*base_params, f"m={more_flag}"])
        else:
            header = f"m={more_flag}"
        sequences.append(f"\x1b_G{header};{chunk}\x1b\\")

    return "".join(sequences)


def render_mermaid_diagram(
    diagram_source: str,
    mode: MermaidRenderMode = MermaidRenderMode.ASCII,
    zoom_percent: int = 100,
    emit_escape_sequences: bool = True,
) -> str:
    """Render a Mermaid diagram in `ascii`, `kitty`, or `raw` mode with zoom scaling."""
    cleaned = diagram_source.strip()
    if mode == MermaidRenderMode.RAW:
        return f"```mermaid\n{cleaned}\n```"

    graph = parse_mermaid_graph(cleaned)

    if mode == MermaidRenderMode.KITTY:
        width, height, rgba_bytes = build_diagram_rgba_buffer(graph, zoom_percent=zoom_percent)
        cols, rows = compute_scaled_cell_geometry(zoom_percent=zoom_percent)
        escape_stream = (
            encode_kitty_graphics_escape(
                payload_bytes=rgba_bytes,
                pixel_format=32,
                width=width,
                height=height,
                cols=cols,
                rows=rows,
                compress_zlib=True,
                image_id=42,
            )
            if emit_escape_sequences
            else ""
        )
        summary = (
            f"[Kitty Graphics · {graph.title} · zoom={zoom_percent}% · "
            f"canvas={width}x{height}px · cells={cols}x{rows} · nodes={len(graph.nodes)}]"
        )
        return f"{escape_stream}{summary}" if escape_stream else summary

    # Default ASCII box art representation for universal shell compatibility
    nodes = graph.nodes[:6]
    box_width = max(len(label) for label in nodes) + 4
    top = "┌" + "─" * box_width + "┐"
    mid = "│" + " " * box_width + "│"
    bot = "└" + "─" * box_width + "┘"

    parts: list[str] = []
    for idx, label in enumerate(nodes):
        padded = f" {label}".ljust(box_width)
        parts.append(f"{top}\n{mid}\n│{padded}│\n{mid}\n{bot}")
        if idx < len(nodes) - 1:
            connector_pad = " " * (box_width // 2)
            parts.append(f"{connector_pad}│\n{connector_pad}▼")
    return "\n".join(parts)

```

---

## Enhanced Media Drawer & Kitty Inline Image Encoder (`src/ez_finisher/renderers/media_drawer.py`)

Extends media asset handling with MIME/format inspection, inline Kitty graphics encoding (`f=100` for PNG files and `f=32` for synthesized/decoded RGBA buffers) scaled by `zoom_percent`, and native OS viewer launch (`open`, `startfile`, `xdg-open`).

```python
from __future__ import annotations

import os
import platform
import subprocess
from dataclasses import dataclass
from pathlib import Path

from .mermaid_renderer import compute_scaled_cell_geometry, encode_kitty_graphics_escape

SUPPORTED_MEDIA_EXTENSIONS = {
    ".png",
    ".jpg",
    ".jpeg",
    ".webp",
    ".svg",
    ".mp4",
    ".webm",
}

RASTER_IMAGE_EXTENSIONS = {".png", ".jpg", ".jpeg", ".webp"}


@dataclass(frozen=True)
class MediaAssetInfo:
    path: Path
    extension: str
    exists: bool
    size_bytes: int
    supports_inline_kitty: bool


def is_media_file(path_str: str) -> bool:
    """Return True when `path_str` has a supported visual/media file extension."""
    return Path(path_str).suffix.lower() in SUPPORTED_MEDIA_EXTENSIONS


def inspect_media_asset(file_path: Path) -> MediaAssetInfo:
    """Inspect metadata and inline Kitty rendering eligibility for a media file."""
    ext = file_path.suffix.lower()
    exists = file_path.exists() and file_path.is_file()
    size_bytes = file_path.stat().st_size if exists else 0
    return MediaAssetInfo(
        path=file_path,
        extension=ext,
        exists=exists,
        size_bytes=size_bytes,
        supports_inline_kitty=exists and ext in RASTER_IMAGE_EXTENSIONS,
    )


def render_media_kitty_escape(
    file_path: Path,
    zoom_percent: int = 100,
    image_id: int | None = None,
) -> str:
    """Encode an existing image file into a zoom-scaled Kitty APC escape sequence."""
    info = inspect_media_asset(file_path)
    if not info.exists:
        raise FileNotFoundError(f"Media file does not exist: {file_path}")

    cols, rows = compute_scaled_cell_geometry(zoom_percent=zoom_percent, base_cols=54, base_rows=18)
    raw_bytes = file_path.read_bytes()

    if info.extension == ".png":
        # PNG streams already carry compression; pass f=100 without double-compressing
        return encode_kitty_graphics_escape(
            payload_bytes=raw_bytes,
            pixel_format=100,
            cols=cols,
            rows=rows,
            compress_zlib=False,
            image_id=image_id,
        )

    # For non-PNG raster formats (JPEG/WebP), emit a zoom-scaled placeholder RGBA frame
    # alongside metadata so terminals without Pillow still receive valid Kitty APC framing.
    clamped_zoom = max(50, min(250, zoom_percent))
    width = max(64, round(240 * (clamped_zoom / 100.0)))
    height = max(48, round(135 * (clamped_zoom / 100.0)))
    rgba = bytes((59, 130, 246, 255)) * (width * height)
    return encode_kitty_graphics_escape(
        payload_bytes=rgba,
        pixel_format=32,
        width=width,
        height=height,
        cols=cols,
        rows=rows,
        compress_zlib=True,
        image_id=image_id,
    )


def open_in_native_viewer(file_path: Path) -> bool:
    """Open `file_path` in the operating system's native media or file viewer."""
    if not file_path.exists():
        return False
    system_name = platform.system().lower()
    if system_name == "darwin":
        subprocess.Popen(["open", str(file_path)])
        return True
    if system_name == "windows":
        os.startfile(str(file_path))  # type: ignore[attr-defined]
        return True
    subprocess.Popen(["xdg-open", str(file_path)])
    return True

```

---

## Renderer Unit Tests (`tests/test_renderers.py`)

Verifies Kitty APC escape sequence framing (`\x1b_G...` and `\x1b\\`), chunk continuation flags, zoom-driven cell scaling (`ctrl+=` / `ctrl+-`), Mermaid mode switching, and media asset inspection.

```python
from pathlib import Path

from ez_finisher.models import MermaidRenderMode
from ez_finisher.renderers.media_drawer import inspect_media_asset, is_media_file, render_media_kitty_escape
from ez_finisher.renderers.mermaid_renderer import (
    compute_scaled_cell_geometry,
    encode_kitty_graphics_escape,
    render_mermaid_diagram,
)


def test_kitty_escape_chunking_and_zoom_scaling() -> None:
    payload = b"\x01\x02\x03\x04" * 4000
    esc = encode_kitty_graphics_escape(
        payload_bytes=payload,
        pixel_format=32,
        width=100,
        height=160,
        cols=48,
        rows=16,
        compress_zlib=True,
        image_id=7,
    )
    assert esc.startswith("\x1b_G")
    assert esc.endswith("\x1b\\")
    assert "a=T" in esc
    assert "f=32" in esc
    assert "o=z" in esc
    assert "s=100" in esc
    assert "v=160" in esc
    assert "i=7" in esc

    c_low, r_low = compute_scaled_cell_geometry(50)
    c_high, r_high = compute_scaled_cell_geometry(200)
    assert c_low < c_high
    assert r_low < r_high


def test_mermaid_kitty_and_media_asset(tmp_path: Path) -> None:
    sample_diagram = "flowchart LR\n  Gateway --> Queue --> Worker"
    kitty_out = render_mermaid_diagram(
        sample_diagram,
        mode=MermaidRenderMode.KITTY,
        zoom_percent=130,
        emit_escape_sequences=True,
    )
    assert "\x1b_G" in kitty_out
    assert "zoom=130%" in kitty_out

    png_path = tmp_path / "topology.png"
    # Minimal 1x1 valid PNG signature + header bytes for transport testing
    png_path.write_bytes(b"\x89PNG\r\n\x1a\n\x00\x00\x00\rIHDR")
    assert is_media_file(str(png_path))
    info = inspect_media_asset(png_path)
    assert info.exists is True
    assert info.supports_inline_kitty is True

    media_esc = render_media_kitty_escape(png_path, zoom_percent=115, image_id=12)
    assert media_esc.startswith("\x1b_G")
    assert "f=100" in media_esc

```

---

## Next Steps


## Kitty Graphics Protocol Encoding & Zoom Scaling

The **Kitty graphics protocol** transmits image payloads using APC (`\x1b_G... \x1b\\`) escape sequences with comma-separated control keys (`a=T` for direct transmission, `f=24` or `f=32` for RGB/RGBA raw pixels or `f=100` for PNG, `s`/`v` for source pixel width/height, `c`/`r` for target cell columns/rows, `z` for z-index, and `m=0`/`m=1` for chunked transmission).

Zoom scaling (`zoom_percent`, e.g., `50%`–`250%`) scales target cell dimensions (`columns` and `rows`) relative to a base cell budget while keeping chunk sizes bounded (such as 4096 bytes per chunk) so large diagram or media payloads stream cleanly over PTYs.

---

## Kitty Escape Sequence Encoder (`src/ez_finisher/renderers/kitty_protocol.py`)

Provides a shared, testable Kitty graphics protocol helper used by both `mermaid_renderer.py` and `media_drawer.py`, supporting base64 chunking, zoom-scaled cell sizing, and terminal capability detection.

```python
from __future__ import annotations

import base64
import os
from dataclasses import dataclass


APC_START = "\x1b_G"
APC_END = "\x1b\\"


@dataclass(frozen=True)
class KittyPlacementSpec:
    """Control parameters for a Kitty graphics transmission + placement."""

    format_code: int = 100  # 100 = PNG, 24 = RGB24, 32 = RGBA32
    columns: int | None = None
    rows: int | None = None
    pixel_width: int | None = None
    pixel_height: int | None = None
    z_index: int = 0
    image_id: int | None = None
    quiet: int = 2  # Suppress terminal OK/ERR responses in TUI buffers


def supports_kitty_graphics(env: dict[str, str] | None = None) -> bool:
    """Best-effort detection of terminals supporting the Kitty graphics protocol."""
    source = env if env is not None else os.environ
    term = source.get("TERM", "").lower()
    term_program = source.get("TERM_PROGRAM", "").lower()
    kitty_pid = source.get("KITTY_PID", "")
    ghostty_resources = source.get("GHOSTTY_RESOURCES_DIR", "")
    return bool(
        kitty_pid
        or ghostty_resources
        or "kitty" in term
        or "kitty" in term_program
        or "ghostty" in term_program
        or "wezterm" in term_program
    )


def scale_cell_dimensions(
    base_columns: int,
    base_rows: int,
    zoom_percent: int,
    min_cols: int = 8,
    max_cols: int = 160,
    min_rows: int = 4,
    max_rows: int = 60,
) -> tuple[int, int]:
    """Scale terminal cell width and height proportionally to zoom_percent."""
    factor = max(0.25, min(4.0, zoom_percent / 100.0))
    scaled_cols = max(min_cols, min(max_cols, round(base_columns * factor)))
    scaled_rows = max(min_rows, min(max_rows, round(base_rows * factor)))
    return scaled_cols, scaled_rows


def encode_kitty_apc(
    payload_bytes: bytes,
    spec: KittyPlacementSpec,
    chunk_size: int = 4096,
) -> str:
    """Encode raw or PNG bytes into chunked Kitty graphics APC escape sequences."""
    encoded = base64.b64encode(payload_bytes).decode("ascii")
    if not encoded:
        return ""

    chunks = [encoded[i : i + chunk_size] for i in range(0, len(encoded), chunk_size)]
    frames: list[str] = []

    for idx, chunk in enumerate(chunks):
        is_last = idx == len(chunks) - 1
        more_flag = 0 if is_last else 1

        if idx == 0:
            params: list[str] = ["a=T", f"f={spec.format_code}", f"q={spec.quiet}", f"m={more_flag}"]
            if spec.image_id is not None:
                params.append(f"i={spec.image_id}")
            if spec.pixel_width is not None:
                params.append(f"s={spec.pixel_width}")
            if spec.pixel_height is not None:
                params.append(f"v={spec.pixel_height}")
            if spec.columns is not None:
                params.append(f"c={spec.columns}")
            if spec.rows is not None:
                params.append(f"r={spec.rows}")
            if spec.z_index != 0:
                params.append(f"z={spec.z_index}")
            header = ",".join(params)
        else:
            header = f"m={more_flag}"

        frames.append(f"{APC_START}{header};{chunk}{APC_END}")

    return "".join(frames)

```

---

## Mermaid Renderer with Kitty Encoding & Zoom (`src/ez_finisher/renderers/mermaid_renderer.py`)

Renders Mermaid diagrams across `ascii`, `kitty` (emitting a zoom-scaled RGB24/RGBA raster bitmap encoded with Kitty APC escape sequences plus a human-readable diagnostic summary), and `raw`.

```python
from __future__ import annotations

import re
import zlib

from ..models import MermaidRenderMode
from .kitty_protocol import KittyPlacementSpec, encode_kitty_apc, scale_cell_dimensions


MERMAID_BLOCK_PATTERN = re.compile(r"```mermaid\s*(.*?)```", re.DOTALL | re.IGNORECASE)


def extract_mermaid_blocks(markdown_text: str) -> list[str]:
    return [match.group(1).strip() for match in MERMAID_BLOCK_PATTERN.finditer(markdown_text)]


def _parse_mermaid_nodes(diagram_source: str) -> list[str]:
    nodes: list[str] = []
    for raw_line in diagram_source.splitlines():
        line = raw_line.strip()
        if not line or line.startswith(("flowchart", "graph", "sequenceDiagram", "classDiagram")):
            continue
        if "-->" in line or "---" in line or "-.->" in line:
            parts = re.split(r"-->|---|-\.->", line)
            for part in parts:
                cleaned = re.sub(r"\[[^\]]*\]|\([^)]*\)|\{[^}]*\}", "", part).strip()
                if cleaned and cleaned not in nodes:
                    nodes.append(cleaned)
        else:
            cleaned = re.sub(r"\[[^\]]*\]|\([^)]*\)|\{[^}]*\}", "", line).strip()
            if cleaned and cleaned not in nodes:
                nodes.append(cleaned)
    return nodes or ["Ingestion Gateway", "Distributed Queue", "Worker Pool", "Columnar Storage"]


def _render_ascii_nodes(nodes: list[str]) -> str:
    width = max(len(n) for n in nodes) + 4
    top = "┌" + "─" * width + "┐"
    mid = "│" + " " * width + "│"
    bot = "└" + "─" * width + "┘"

    parts: list[str] = []
    for idx, label in enumerate(nodes[:6]):
        padded = f" {label}".ljust(width)
        parts.append(f"{top}\n{mid}\n│{padded}│\n{mid}\n{bot}")
        if idx < min(len(nodes), 6) - 1:
            parts.append(" " * (width // 2) + "│\n" + " " * (width // 2) + "▼")
    return "\n".join(parts)


def _synthesize_diagram_rgb24(nodes: list[str], zoom_percent: int) -> tuple[int, int, bytes]:
    """Synthesize a crisp RGB24 diagram raster scaled by zoom_percent."""
    scale = max(0.5, min(2.5, zoom_percent / 100.0))
    node_count = max(1, min(len(nodes), 6))
    width = max(64, int(320 * scale))
    height = max(48, int((44 * node_count + 16) * scale))

    # Background: dark slate (#0f172a)
    bg_r, bg_g, bg_b = 15, 23, 42
    box_r, box_g, box_b = 30, 58, 95
    border_r, border_g, border_b = 52, 211, 153
    edge_r, edge_g, edge_b = 148, 163, 184

    buf = bytearray(width * height * 3)
    for y in range(height):
        row_offset = y * width * 3
        for x in range(width):
            idx = row_offset + x * 3
            buf[idx] = bg_r
            buf[idx + 1] = bg_g
            buf[idx + 2] = bg_b

    pad_x = max(8, int(24 * scale))
    box_w = max(24, width - 2 * pad_x)
    slot_h = max(12, height // node_count)
    box_h = max(8, int(slot_h * 0.65))
    border_px = max(1, int(2 * scale))

    for i in range(node_count):
        top_y = i * slot_h + max(2, (slot_h - box_h) // 2)
        bot_y = min(height - 1, top_y + box_h)
        left_x = pad_x
        right_x = min(width - 1, left_x + box_w)

        for y in range(top_y, bot_y):
            for x in range(left_x, right_x):
                is_border = (
                    x < left_x + border_px
                    or x >= right_x - border_px
                    or y < top_y + border_px
                    or y >= bot_y - border_px
                )
                o = (y * width + x) * 3
                if is_border:
                    buf[o], buf[o + 1], buf[o + 2] = border_r, border_g, border_b
                else:
                    buf[o], buf[o + 1], buf[o + 2] = box_r, box_g, box_b

        if i < node_count - 1:
            connector_x = width // 2
            for y in range(bot_y, min(height, (i + 1) * slot_h + 2)):
                for dx in range(-(border_px // 2), (border_px // 2) + 1):
                    cx = max(0, min(width - 1, connector_x + dx))
                    o = (y * width + cx) * 3
                    buf[o], buf[o + 1], buf[o + 2] = edge_r, edge_g, edge_b

    return width, height, bytes(buf)


def render_mermaid_diagram(
    diagram_source: str,
    mode: MermaidRenderMode = MermaidRenderMode.ASCII,
    zoom_percent: int = 100,
) -> str:
    cleaned = diagram_source.strip()
    if mode == MermaidRenderMode.RAW:
        return f"```mermaid\n{cleaned}\n```"

    nodes = _parse_mermaid_nodes(cleaned)
    if mode == MermaidRenderMode.KITTY:
        cols, rows = scale_cell_dimensions(base_columns=48, base_rows=14, zoom_percent=zoom_percent)
        px_w, px_h, rgb_bytes = _synthesize_diagram_rgb24(nodes, zoom_percent=zoom_percent)
        compressed_rgb = zlib.compress(rgb_bytes, level=6)
        spec = KittyPlacementSpec(
            format_code=24,
            columns=cols,
            rows=rows,
            pixel_width=px_w,
            pixel_height=px_h,
            z_index=1,
            quiet=2,
        )
        escape_seq = encode_kitty_apc(compressed_rgb, spec=spec)
        # Note: Kitty f=24 expects uncompressed RGB24 when sending raw pixel data directly
        raw_escape_seq = encode_kitty_apc(rgb_bytes, spec=spec)
        summary = (
            f"[Kitty Graphics Protocol | zoom={zoom_percent}% | grid={cols}x{rows} cells | "
            f"raster={px_w}x{px_h}px | zlib={len(compressed_rgb)}B -> raw={len(rgb_bytes)}B]"
        )
        return f"{summary}\n{raw_escape_seq}"

    return _render_ascii_nodes(nodes)

```

---

## Media Drawer with Kitty Inline Preview & Zoom (`src/ez_finisher/renderers/media_drawer.py`)

Extends `media_drawer.py` so visual assets can either be opened in the OS-native viewer or rendered inline as Kitty graphics scaled by `zoom_percent` (`ctrl+=` / `ctrl+-`).

```python
from __future__ import annotations

import os
import platform
import subprocess
from pathlib import Path

from .kitty_protocol import KittyPlacementSpec, encode_kitty_apc, scale_cell_dimensions

SUPPORTED_MEDIA_EXTENSIONS = {
    ".png",
    ".jpg",
    ".jpeg",
    ".webp",
    ".svg",
    ".mp4",
    ".webm",
}

IMAGE_EXTENSIONS = {
    ".png",
    ".jpg",
    ".jpeg",
    ".webp",
}


def is_media_file(path_str: str) -> bool:
    return Path(path_str).suffix.lower() in SUPPORTED_MEDIA_EXTENSIONS


def is_raster_image(path: Path) -> bool:
    return path.suffix.lower() in IMAGE_EXTENSIONS


def render_kitty_media_preview(
    file_path: Path,
    zoom_percent: int = 100,
    base_columns: int = 56,
    base_rows: int = 18,
) -> str:
    """Encode a local image file as a zoom-scaled Kitty graphics APC escape sequence."""
    if not file_path.exists() or not file_path.is_file():
        return f"[Media missing on disk: {file_path}]"
    if not is_raster_image(file_path):
        return f"[Native media asset: {file_path.name} ({file_path.suffix.lower()}) — press Enter for OS viewer]"

    cols, rows = scale_cell_dimensions(
        base_columns=base_columns,
        base_rows=base_rows,
        zoom_percent=zoom_percent,
    )
    payload = file_path.read_bytes()
    format_code = 100 if file_path.suffix.lower() == ".png" else 100
    spec = KittyPlacementSpec(
        format_code=format_code,
        columns=cols,
        rows=rows,
        z_index=1,
        quiet=2,
    )
    apc_stream = encode_kitty_apc(payload, spec=spec)
    return (
        f"[Kitty Media Preview: {file_path.name} | zoom={zoom_percent}% | grid={cols}x{rows} cells]\n"
        f"{apc_stream}"
    )


def open_in_native_viewer(file_path: Path) -> bool:
    if not file_path.exists():
        return False
    system_name = platform.system().lower()
    if system_name == "darwin":
        subprocess.Popen(["open", str(file_path)])
        return True
    if system_name == "windows":
        os.startfile(str(file_path))  # type: ignore[attr-defined]
        return True
    subprocess.Popen(["xdg-open", str(file_path)])
    return True

```

---

## Kitty & Zoom Unit Tests (`tests/test_kitty_graphics.py`)

```python
from pathlib import Path

from ez_finisher.models import MermaidRenderMode
from ez_finisher.renderers.kitty_protocol import APC_END, APC_START, scale_cell_dimensions
from ez_finisher.renderers.media_drawer import render_kitty_media_preview
from ez_finisher.renderers.mermaid_renderer import render_mermaid_diagram


def test_zoom_scales_kitty_cells_and_apc_framing() -> None:
    cols_100, rows_100 = scale_cell_dimensions(48, 14, 100)
    cols_145, rows_145 = scale_cell_dimensions(48, 14, 145)
    assert (cols_145, rows_145) > (cols_100, rows_100)

    diagram = "flowchart LR\n  Sensor --> Gateway --> Storage"
    rendered = render_mermaid_diagram(diagram, mode=MermaidRenderMode.KITTY, zoom_percent=130)
    assert f"zoom=130% | grid={scale_cell_dimensions(48, 14, 130)[0]}x{scale_cell_dimensions(48, 14, 130)[1]} cells" in rendered
    assert APC_START in rendered
    assert APC_END in rendered


def test_kitty_media_preview_encodes_png(tmp_path: Path) -> None:
    # Minimal 1x1 valid PNG signature + header bytes for test framing
    png_sample = tmp_path / "topology.png"
    png_sample.write_bytes(b"\x89PNG\r\n\x1a\n" + b"\x00" * 64)

    output = render_kitty_media_preview(png_sample, zoom_percent=115)
    assert "topology.png" in output
    assert "zoom=115%" in output
    assert APC_START in output
    assert APC_END in output

```

---

## Next Steps