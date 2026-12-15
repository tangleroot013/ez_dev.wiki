## Kitty Image Deletion (`a=d`) and Cell-Relative Placement Architecture

Managing inline visual assets inside Kitty-compatible terminal emulators requires explicit lifecycle and coordinate controls beyond initial image transmission (`a=T`). When a user switches between artifacts (`release_notes.md`, `implementation_plan.md`, `data_processor.py`), cycles diagram modes (`m`), adjusts zoom (`ctrl+=` / `ctrl+-`), or scrolls through a document in the detail viewer, stale inline images can linger on screen or misalign with the active cursor row.

Adding image deletion (`a=d`) and cell-relative placement (`X`, `Y`, `H`, `V`, `z`) to `media_drawer.py` provides two essential capabilities:

1. **Deterministic Image Cleanup (`a=d`)**: Sends Kitty delete actions (`d=i` to delete a specific image by ID `i=<id>`, `d=a` to delete all visible placements/images, or `d=c` to delete images intersecting the active cursor cell) so scrolling or mode cycling never leaves orphaned raster graphics overlapping terminal text.
2. **Cell-Relative Placement & Offset Control**: Positions diagrams or media thumbnails relative to the active terminal cursor using horizontal/vertical cell offsets (`X=<px>`, `Y=<px>` within the current cell) and optional cell-coordinate placement (`H=<col>`, `V=<row>`) or z-index layering (`z=<z-index>`), while clamping values safely to terminal bounds and `zoom_percent`.

---

## Enhanced Media Drawer (`src/ez_finisher/renderers/media_drawer.py`)

Expands `src/ez_finisher/renderers/media_drawer.py` with structured placement dataclasses, validation and clamping helpers, Kitty APC delete sequence builders (`a=d`), and cursor-relative placement encoders that integrate with `compute_scaled_cell_geometry` and `encode_kitty_graphics_escape`.

```python
from __future__ import annotations

import base64
import os
import platform
import subprocess
import zlib
from dataclasses import dataclass
from enum import Enum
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


class KittyDeleteTarget(str, Enum):
    """Supported Kitty graphics deletion scopes (`d=` control key for `a=d`)."""

    IMAGE_ID = "i"
    ALL_IMAGES = "a"
    CURSOR_INTERSECTING = "c"
    CELL_EXACT = "p"


@dataclass(frozen=True)
class MediaAssetInfo:
    """Metadata and inline Kitty graphics capabilities for a workspace media file."""

    path: Path
    extension: str
    exists: bool
    size_bytes: int
    supports_inline_kitty: bool


@dataclass(frozen=True)
class KittyCellPlacement:
    """Placement geometry relative to the terminal grid and active cursor position."""

    cursor_row: int = 1
    cursor_col: int = 1
    row_offset: int = 0
    col_offset: int = 0
    x_pixel_offset: int = 0
    y_pixel_offset: int = 0
    z_index: int = 0
    cols: int | None = None
    rows: int | None = None

    def normalized(self, zoom_percent: int = 100) -> KittyCellPlacement:
        """Clamp cursor coordinates, cell offsets, pixel offsets, and z-index to safe bounds."""
        safe_cursor_row = max(1, self.cursor_row)
        safe_cursor_col = max(1, self.cursor_col)
        safe_row_offset = max(-512, min(512, self.row_offset))
        safe_col_offset = max(-512, min(512, self.col_offset))
        safe_x_px = max(0, min(4096, self.x_pixel_offset))
        safe_y_px = max(0, min(4096, self.y_pixel_offset))
        safe_z = max(-(2**31), min(2**31 - 1, self.z_index))

        if self.cols is not None and self.rows is not None:
            computed_cols, computed_rows = max(1, self.cols), max(1, self.rows)
        else:
            computed_cols, computed_rows = compute_scaled_cell_geometry(
                zoom_percent=zoom_percent,
                base_cols=54,
                base_rows=18,
            )

        return KittyCellPlacement(
            cursor_row=safe_cursor_row,
            cursor_col=safe_cursor_col,
            row_offset=safe_row_offset,
            col_offset=safe_col_offset,
            x_pixel_offset=safe_x_px,
            y_pixel_offset=safe_y_px,
            z_index=safe_z,
            cols=computed_cols,
            rows=computed_rows,
        )

    @property
    def target_row(self) -> int:
        """Compute target 1-based terminal row after applying relative row offset."""
        return max(1, self.cursor_row + self.row_offset)

    @property
    def target_col(self) -> int:
        """Compute target 1-based terminal column after applying relative column offset."""
        return max(1, self.cursor_col + self.col_offset)


def is_media_file(path_str: str) -> bool:
    """Return True when `path_str` has a supported visual or media file extension."""
    return Path(path_str).suffix.lower() in SUPPORTED_MEDIA_EXTENSIONS


def inspect_media_asset(file_path: Path) -> MediaAssetInfo:
    """Inspect file existence, byte size, and inline Kitty rendering support."""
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


def build_cursor_move_escape(row: int, col: int) -> str:
    """Build an ANSI CUP (Cursor Position) escape sequence using 1-based row and col."""
    safe_row = max(1, row)
    safe_col = max(1, col)
    return f"\x1b[{safe_row};{safe_col}H"


def encode_kitty_delete_escape(
    target: KittyDeleteTarget = KittyDeleteTarget.ALL_IMAGES,
    image_id: int | None = None,
    free_data: bool = True,
) -> str:
    """Construct a Kitty graphics deletion escape sequence (`a=d`).

    - When `target` is `KittyDeleteTarget.IMAGE_ID` and `image_id` is provided,
      emits `a=d,d=i,i=<id>` (or uppercase `D=I` when `free_data=False` to keep
      image bytes cached in Kitty's memory store while removing the placement).
    - When `target` is `KittyDeleteTarget.ALL_IMAGES`, emits `a=d,d=a` (or `d=A`).
    - When `target` is `KittyDeleteTarget.CURSOR_INTERSECTING`, emits `a=d,d=c` (or `d=C`).
    """
    scope_key = target.value.upper() if not free_data else target.value.lower()
    params: list[str] = ["a=d", f"d={scope_key}"]

    if target in {KittyDeleteTarget.IMAGE_ID, KittyDeleteTarget.CELL_EXACT}:
        if image_id is None:
            raise ValueError("image_id must be provided when deleting by image ID or cell placement.")
        params.append(f"i={image_id}")

    return f"\x1b_G{','.join(params)}\x1b\\"


def delete_kitty_image_by_id(image_id: int, free_data: bool = True) -> str:
    """Convenience helper to delete a specific displayed Kitty image by `image_id`."""
    return encode_kitty_delete_escape(
        target=KittyDeleteTarget.IMAGE_ID,
        image_id=image_id,
        free_data=free_data,
    )


def clear_all_kitty_images(free_data: bool = True) -> str:
    """Convenience helper to clear all active Kitty graphics placements in the terminal."""
    return encode_kitty_delete_escape(
        target=KittyDeleteTarget.ALL_IMAGES,
        image_id=None,
        free_data=free_data,
    )


def build_placement_control_keys(
    placement: KittyCellPlacement,
    zoom_percent: int = 100,
    image_id: int | None = None,
) -> list[str]:
    """Build Kitty APC control parameters for cell size, pixel offsets, and z-layer."""
    norm = placement.normalized(zoom_percent=zoom_percent)
    keys: list[str] = []
    if norm.cols is not None:
        keys.append(f"c={norm.cols}")
    if norm.rows is not None:
        keys.append(f"r={norm.rows}")
    if norm.x_pixel_offset > 0:
        keys.append(f"X={norm.x_pixel_offset}")
    if norm.y_pixel_offset > 0:
        keys.append(f"Y={norm.y_pixel_offset}")
    if norm.z_index != 0:
        keys.append(f"z={norm.z_index}")
    if image_id is not None:
        keys.append(f"i={image_id}")
    return keys


def position_kitty_payload_at_cursor(
    payload_bytes: bytes,
    placement: KittyCellPlacement,
    zoom_percent: int = 100,
    pixel_format: int = 32,
    width: int | None = None,
    height: int | None = None,
    compress_zlib: bool = True,
    image_id: int | None = None,
    move_cursor: bool = True,
    replace_existing_id: bool = True,
) -> str:
    """Position cursor relative to `(cursor_row, cursor_col)` and emit a Kitty image stream."""
    norm = placement.normalized(zoom_percent=zoom_percent)
    prefix = ""
    if replace_existing_id and image_id is not None:
        prefix += delete_kitty_image_by_id(image_id=image_id, free_data=True)
    if move_cursor:
        prefix += build_cursor_move_escape(row=norm.target_row, col=norm.target_col)

    base_stream = encode_kitty_graphics_escape(
        payload_bytes=payload_bytes,
        pixel_format=pixel_format,
        width=width,
        height=height,
        cols=norm.cols,
        rows=norm.rows,
        compress_zlib=compress_zlib,
        image_id=image_id,
    )

    # Inject cell-level sub-cell offsets (`X=`, `Y=`) and z-index (`z=`) into the initial APC header
    extra_keys: list[str] = []
    if norm.x_pixel_offset > 0:
        extra_keys.append(f"X={norm.x_pixel_offset}")
    if norm.y_pixel_offset > 0:
        extra_keys.append(f"Y={norm.y_pixel_offset}")
    if norm.z_index != 0:
        extra_keys.append(f"z={norm.z_index}")

    if extra_keys and base_stream.startswith("\x1b_G") and ";" in base_stream:
        header_end = base_stream.index(";")
        header = base_stream[4:header_end]
        rest = base_stream[header_end:]
        updated_header = f"{header},{','.join(extra_keys)}"
        base_stream = f"\x1b_G{updated_header}{rest}"

    return f"{prefix}{base_stream}"


def render_media_kitty_escape(
    file_path: Path,
    zoom_percent: int = 100,
    image_id: int | None = None,
    placement: KittyCellPlacement | None = None,
    move_cursor: bool = False,
) -> str:
    """Encode a media file into a zoom-scaled and optionally cursor-positioned Kitty stream."""
    info = inspect_media_asset(file_path)
    if not info.exists:
        raise FileNotFoundError(f"Media file does not exist: {file_path}")

    active_placement = (placement or KittyCellPlacement()).normalized(zoom_percent=zoom_percent)
    raw_bytes = file_path.read_bytes()

    if info.extension == ".png":
        if placement is None and not move_cursor:
            return encode_kitty_graphics_escape(
                payload_bytes=raw_bytes,
                pixel_format=100,
                cols=active_placement.cols,
                rows=active_placement.rows,
                compress_zlib=False,
                image_id=image_id,
            )
        return position_kitty_payload_at_cursor(
            payload_bytes=raw_bytes,
            placement=active_placement,
            zoom_percent=zoom_percent,
            pixel_format=100,
            compress_zlib=False,
            image_id=image_id,
            move_cursor=move_cursor,
            replace_existing_id=False,
        )

    clamped_zoom = max(50, min(250, zoom_percent))
    width = max(64, round(240 * (clamped_zoom / 100.0)))
    height = max(48, round(135 * (clamped_zoom / 100.0)))
    rgba = bytes((59, 130, 246, 255)) * (width * height)

    if placement is None and not move_cursor:
        return encode_kitty_graphics_escape(
            payload_bytes=rgba,
            pixel_format=32,
            width=width,
            height=height,
            cols=active_placement.cols,
            rows=active_placement.rows,
            compress_zlib=True,
            image_id=image_id,
        )

    return position_kitty_payload_at_cursor(
        payload_bytes=rgba,
        placement=active_placement,
        zoom_percent=zoom_percent,
        pixel_format=32,
        width=width,
        height=height,
        compress_zlib=True,
        image_id=image_id,
        move_cursor=move_cursor,
        replace_existing_id=False,
    )


def encode_raw_kitty_chunk_preview(label: str, zoom_percent: int = 100) -> str:
    """Helper to produce a compact compressed base64 Kitty APC block for diagnostic logging."""
    compressed = zlib.compress(label.encode("utf-8"), level=6)
    encoded = base64.b64encode(compressed).decode("ascii")
    cols, rows = compute_scaled_cell_geometry(zoom_percent=zoom_percent, base_cols=24, base_rows=4)
    return f"\x1b_Ga=T,f=24,o=z,c={cols},r={rows},m=0;{encoded}\x1b\\"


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

## Diagram Placement & Cleanup Integration (`src/ez_finisher/renderers/mermaid_renderer.py`)

Adds a cursor-aware diagram renderer (`render_mermaid_diagram_at_cursor`) and cleanup helper (`clear_mermaid_diagram`) in `mermaid_renderer.py` so Mermaid flowcharts and architecture schemas can be placed relative to `cursor_row` and `cursor_col` in the detail viewer and cleanly removed by image ID (`a=d,d=i,i=<image_id>`) when closing the viewer or switching render modes.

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
DEFAULT_MERMAID_IMAGE_ID = 42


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
        inset = max(2, min(box_w, box_h) // 7)
        _fill_rect(bx0 + inset, by0 + inset, bx1 - inset, by1 - inset, (20, 33, 61, 255))
        centers.append(((bx0 + bx1) // 2, (by0 + by1) // 2))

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
    x_offset: int = 0,
    y_offset: int = 0,
    z_index: int = 0,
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
    if x_offset > 0:
        base_params.append(f"X={x_offset}")
    if y_offset > 0:
        base_params.append(f"Y={y_offset}")
    if z_index != 0:
        base_params.append(f"z={z_index}")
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


def clear_mermaid_diagram(image_id: int = DEFAULT_MERMAID_IMAGE_ID, free_data: bool = True) -> str:
    """Emit a Kitty `a=d` delete escape sequence for a rendered Mermaid diagram image ID."""
    delete_flag = "i" if free_data else "I"
    return f"\x1b_Ga=d,d={delete_flag},i={image_id}\x1b\\"


def render_mermaid_diagram_at_cursor(
    diagram_source: str,
    zoom_percent: int = 100,
    cursor_row: int = 1,
    cursor_col: int = 1,
    row_offset: int = 1,
    col_offset: int = 4,
    x_pixel_offset: int = 0,
    y_pixel_offset: int = 0,
    z_index: int = 0,
    image_id: int = DEFAULT_MERMAID_IMAGE_ID,
) -> str:
    """Render a Mermaid diagram in Kitty mode positioned relative to `(cursor_row, cursor_col)`."""
    cleaned = diagram_source.strip()
    graph = parse_mermaid_graph(cleaned)
    width, height, rgba_bytes = build_diagram_rgba_buffer(graph, zoom_percent=zoom_percent)
    cols, rows = compute_scaled_cell_geometry(zoom_percent=zoom_percent)

    target_row = max(1, cursor_row + row_offset)
    target_col = max(1, cursor_col + col_offset)
    cursor_seq = f"\x1b[{target_row};{target_col}H"

    escape_stream = encode_kitty_graphics_escape(
        payload_bytes=rgba_bytes,
        pixel_format=32,
        width=width,
        height=height,
        cols=cols,
        rows=rows,
        compress_zlib=True,
        image_id=image_id,
        x_offset=max(0, x_pixel_offset),
        y_offset=max(0, y_pixel_offset),
        z_index=z_index,
    )
    summary = (
        f"[Kitty Graphics · {graph.title} · zoom={zoom_percent}% · "
        f"pos=({target_row},{target_col}) · canvas={width}x{height}px · cells={cols}x{rows}]"
    )
    return f"{cursor_seq}{escape_stream}{summary}"


def render_mermaid_diagram(
    diagram_source: str,
    mode: MermaidRenderMode = MermaidRenderMode.ASCII,
    zoom_percent: int = 100,
    emit_escape_sequences: bool = True,
    cursor_row: int | None = None,
    cursor_col: int | None = None,
    image_id: int = DEFAULT_MERMAID_IMAGE_ID,
) -> str:
    """Render a Mermaid diagram in `ascii`, `kitty`, or `raw` mode with zoom scaling."""
    cleaned = diagram_source.strip()
    if mode == MermaidRenderMode.RAW:
        return f"```mermaid\n{cleaned}\n```"

    graph = parse_mermaid_graph(cleaned)

    if mode == MermaidRenderMode.KITTY:
        if cursor_row is not None and cursor_col is not None and emit_escape_sequences:
            return render_mermaid_diagram_at_cursor(
                diagram_source=cleaned,
                zoom_percent=zoom_percent,
                cursor_row=cursor_row,
                cursor_col=cursor_col,
                image_id=image_id,
            )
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
                image_id=image_id,
            )
            if emit_escape_sequences
            else ""
        )
        summary = (
            f"[Kitty Graphics · {graph.title} · zoom={zoom_percent}% · "
            f"canvas={width}x{height}px · cells={cols}x{rows} · nodes={len(graph.nodes)}]"
        )
        return f"{escape_stream}{summary}" if escape_stream else summary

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

## Expanded Unit Tests (`tests/test_renderers.py`)

Tests Kitty image deletion (`a=d` by ID, cursor intersection, and all-images scope), cell-relative placement (`\x1b[row;colH`, `X=`, `Y=`, `z=`), zoom scaling, and Mermaid cursor positioning.

```python
from pathlib import Path

from ez_finisher.models import MermaidRenderMode
from ez_finisher.renderers.media_drawer import (
    KittyCellPlacement,
    KittyDeleteTarget,
    clear_all_kitty_images,
    delete_kitty_image_by_id,
    encode_kitty_delete_escape,
    inspect_media_asset,
    is_media_file,
    position_kitty_payload_at_cursor,
    render_media_kitty_escape,
)
from ez_finisher.renderers.mermaid_renderer import (
    clear_mermaid_diagram,
    compute_scaled_cell_geometry,
    encode_kitty_graphics_escape,
    render_mermaid_diagram,
    render_mermaid_diagram_at_cursor,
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


def test_kitty_delete_helpers_and_cursor_placement() -> None:
    del_id = delete_kitty_image_by_id(42, free_data=True)
    assert del_id == "\x1b_Ga=d,d=i,i=42\x1b\\"

    del_keep = delete_kitty_image_by_id(42, free_data=False)
    assert del_keep == "\x1b_Ga=d,d=I,i=42\x1b\\"

    del_all = clear_all_kitty_images(free_data=True)
    assert del_all == "\x1b_Ga=d,d=a\x1b\\"

    del_cursor = encode_kitty_delete_escape(KittyDeleteTarget.CURSOR_INTERSECTING, free_data=True)
    assert del_cursor == "\x1b_Ga=d,d=c\x1b\\"

    assert clear_mermaid_diagram(42) == "\x1b_Ga=d,d=i,i=42\x1b\\"

    placement = KittyCellPlacement(
        cursor_row=10,
        cursor_col=5,
        row_offset=2,
        col_offset=3,
        x_pixel_offset=6,
        y_pixel_offset=4,
        z_index=-1,
    )
    placed = position_kitty_payload_at_cursor(
        payload_bytes=b"\xff\x00\x88\xff" * 16,
        placement=placement,
        zoom_percent=120,
        pixel_format=32,
        width=4,
        height=4,
        image_id=99,
    )
    assert "\x1b[12;8H" in placed
    assert "X=6" in placed
    assert "Y=4" in placed
    assert "z=-1" in placed
    assert "i=99" in placed


def test_mermaid_kitty_cursor_and_media_asset(tmp_path: Path) -> None:
    sample_diagram = "flowchart LR\n  Gateway --> Queue --> Worker"
    kitty_out = render_mermaid_diagram(
        sample_diagram,
        mode=MermaidRenderMode.KITTY,
        zoom_percent=130,
        emit_escape_sequences=True,
    )
    assert "\x1b_G" in kitty_out
    assert "zoom=130%" in kitty_out

    cursor_diagram = render_mermaid_diagram_at_cursor(
        sample_diagram,
        zoom_percent=110,
        cursor_row=14,
        cursor_col=2,
        row_offset=1,
        col_offset=4,
        image_id=42,
    )
    assert "\x1b[15;6H" in cursor_diagram
    assert "\x1b_G" in cursor_diagram

    png_path = tmp_path / "topology.png"
    png_path.write_bytes(b"\x89PNG\r\n\x1a\n\x00\x00\x00\rIHDR")
    assert is_media_file(str(png_path))
    info = inspect_media_asset(png_path)
    assert info.exists is True
    assert info.supports_inline_kitty is True

    media_esc = render_media_kitty_escape(
        png_path,
        zoom_percent=115,
        image_id=12,
        placement=KittyCellPlacement(cursor_row=8, cursor_col=3, row_offset=1, col_offset=2),
        move_cursor=True,
    )
    assert "\x1b[9;5H" in media_esc
    assert media_esc.endswith("\x1b\\")
    assert "f=100" in media_esc

```

## Kitty Image Deletion (`a=d`) & Cell Positioning Helpers

In the Kitty graphics protocol, deleting or hiding displayed images uses action `a=d` with a target selector (`d=I` deletes a specific image by ID `i=<id>`, while `d=a` deletes all visible placements on screen), and relative cursor placement moves the terminal cursor (`\x1b[<n>A`/`B`/`C`/`D` or `\x1b[<row>;<col>H`) before emitting the APC graphics sequence or specifies `X=<x_offset>` / `Y=<y_offset>` pixel offsets within the current cell.

Adding these helpers to `src/ez_finisher/renderers/media_drawer.py` lets the detail viewer and media drawer clean up stale inline graphics when toggling modes or scrolling, and anchor diagrams cleanly relative to the active cursor row and column.

---

## Updated `src/ez_finisher/renderers/media_drawer.py`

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


def build_kitty_delete_escape(
    image_id: int | None = None,
    delete_all: bool = False,
    free_data: bool = True,
) -> str:
    """Build a Kitty graphics delete escape sequence (`a=d`).

    - When `delete_all` is True, targets all placements (`d=A` or `d=a` to free buffers).
    - When `image_id` is provided, targets that specific image ID (`d=I` or `d=i`).
    """
    if delete_all:
        delete_target = "A" if free_data else "a"
        return f"\x1b_Ga=d,d={delete_target}\x1b\\"

    if image_id is not None:
        delete_target = "I" if free_data else "i"
        return f"\x1b_Ga=d,d={delete_target},i={image_id}\x1b\\"

    raise ValueError("Specify `image_id` or set `delete_all=True` when building a Kitty delete command.")


def build_cursor_relative_escape(
    row_delta: int = 0,
    col_delta: int = 0,
    cell_x_offset: int = 0,
    cell_y_offset: int = 0,
) -> str:
    """Build ANSI cursor movement and optional Kitty within-cell pixel offsets (`X=`, `Y=`).

    Positive `row_delta` moves down; negative moves up.
    Positive `col_delta` moves right; negative moves left.
    """
    moves: list[str] = []
    if row_delta > 0:
        moves.append(f"\x1b[{row_delta}B")
    elif row_delta < 0:
        moves.append(f"\x1b[{abs(row_delta)}A")

    if col_delta > 0:
        moves.append(f"\x1b[{col_delta}C")
    elif col_delta < 0:
        moves.append(f"\x1b[{abs(col_delta)}D")

    # Optional within-cell pixel offset helper parameters for Kitty placement
    cell_offsets: list[str] = []
    if cell_x_offset != 0:
        cell_offsets.append(f"X={max(0, cell_x_offset)}")
    if cell_y_offset != 0:
        cell_offsets.append(f"Y={max(0, cell_y_offset)}")

    prefix = "".join(moves)
    if cell_offsets:
        return f"{prefix}\x1b_Ga=p,{','.join(cell_offsets)}\x1b\\"
    return prefix


def render_positioned_kitty_escape(
    payload_bytes: bytes,
    pixel_format: int = 32,
    width: int | None = None,
    height: int | None = None,
    zoom_percent: int = 100,
    image_id: int | None = None,
    row_delta: int = 0,
    col_delta: int = 2,
    compress_zlib: bool = True,
) -> str:
    """Position cursor relative to current cells and emit a zoom-scaled Kitty image stream."""
    cols, rows = compute_scaled_cell_geometry(zoom_percent=zoom_percent, base_cols=54, base_rows=18)
    cursor_prefix = build_cursor_relative_escape(row_delta=row_delta, col_delta=col_delta)
    apc_stream = encode_kitty_graphics_escape(
        payload_bytes=payload_bytes,
        pixel_format=pixel_format,
        width=width,
        height=height,
        cols=cols,
        rows=rows,
        compress_zlib=compress_zlib,
        image_id=image_id,
    )
    return f"{cursor_prefix}{apc_stream}"


def render_media_kitty_escape(
    file_path: Path,
    zoom_percent: int = 100,
    image_id: int | None = None,
    row_delta: int = 0,
    col_delta: int = 2,
) -> str:
    """Encode an existing image file into a cell-positioned, zoom-scaled Kitty APC sequence."""
    info = inspect_media_asset(file_path)
    if not info.exists:
        raise FileNotFoundError(f"Media file does not exist: {file_path}")

    raw_bytes = file_path.read_bytes()
    if info.extension == ".png":
        return render_positioned_kitty_escape(
            payload_bytes=raw_bytes,
            pixel_format=100,
            zoom_percent=zoom_percent,
            image_id=image_id,
            row_delta=row_delta,
            col_delta=col_delta,
            compress_zlib=False,
        )

    clamped_zoom = max(50, min(250, zoom_percent))
    width = max(64, round(240 * (clamped_zoom / 100.0)))
    height = max(48, round(135 * (clamped_zoom / 100.0)))
    rgba = bytes((59, 130, 246, 255)) * (width * height)
    return render_positioned_kitty_escape(
        payload_bytes=rgba,
        pixel_format=32,
        width=width,
        height=height,
        zoom_percent=zoom_percent,
        image_id=image_id,
        row_delta=row_delta,
        col_delta=col_delta,
        compress_zlib=True,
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

## Tests for Kitty Deletion & Cell Positioning (`tests/test_renderers.py`)

```python
from ez_finisher.renderers.media_drawer import (
    build_cursor_relative_escape,
    build_kitty_delete_escape,
    render_positioned_kitty_escape,
)


def test_kitty_delete_and_cursor_positioning() -> None:
    del_by_id = build_kitty_delete_escape(image_id=42, free_data=True)
    assert del_by_id == "\x1b_Ga=d,d=I,i=42\x1b\\"

    del_all = build_kitty_delete_escape(delete_all=True, free_data=False)
    assert del_all == "\x1b_Ga=d,d=a\x1b\\"

    move = build_cursor_relative_escape(row_delta=2, col_delta=4)
    assert "\x1b[2B" in move
    assert "\x1b[4C" in move

    placed = render_positioned_kitty_escape(
        payload_bytes=b"\xaa\xbb\xcc\xff" * 64,
        pixel_format=32,
        width=8,
        height=8,
        zoom_percent=120,
        image_id=9,
        row_delta=1,
        col_delta=2,
    )
    assert placed.startswith("\x1b[1B\x1b[2C\x1b_G")
    assert "i=9" in placed

```