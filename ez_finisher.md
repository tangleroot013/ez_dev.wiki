## Repository Architecture (`ez_finisher`)

`ez_finisher` is structured as a modular Python Terminal User Interface (TUI) application for reviewing agent-generated artifacts (code diffs, Markdown implementation plans, Mermaid diagrams, and media files), attaching line-level comments, and approving or rejecting changes before committing them to disk.

```text
ez_finisher/
├── pyproject.toml
├── README.md
├── LICENSE
├── .gitignore
├── config/
│   └── default_keybindings.toml
├── src/
│   └── ez_finisher/
│       ├── __init__.py
│       ├── cli.py
│       ├── models.py
│       ├── state.py
│       ├── watcher.py
│       ├── renderers/
│       │   ├── __init__.py
│       │   ├── diff_viewer.py
│       │   ├── mermaid_renderer.py
│       │   └── media_drawer.py
│       └── ui/
│           ├── __init__.py
│           ├── picker_overlay.py
│           ├── detail_viewer.py
│           └── comment_buffer.py
└── tests/
    ├── __init__.py
    ├── test_state.py
    └── test_renderers.py

```

---

## Core Configuration & Packaging

### `pyproject.toml`

Defines project metadata, dependencies (using `textual` or `rich` + `prompt_toolkit` for responsive terminal UIs), and the `ez-finisher` console entry point.

```toml
[build-system]
requires = ["setuptools>=68.0", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "ez_finisher"
version = "0.2.0"
description = "Interactive TUI artifact reviewer, line-level commenter, and co-steering gatekeeper for autonomous coding agents."
readme = "README.md"
requires-python = ">=3.10"
license = { text = "MIT" }
authors = [
  { name = "ez_finisher Maintainers", email = "maintainers@ezfinisher.dev" }
]
dependencies = [
  "rich>=13.7.0",
  "pydantic>=2.6.0",
  "tomli; python_version < '3.11'"
]

[project.optional-dependencies]
dev = [
  "pytest>=8.0.0",
  "pytest-asyncio>=0.23.0",
  "ruff>=0.4.0"
]

[project.scripts]
ez-finisher = "ez_finisher.cli:main"

[tool.setuptools.packages.find]
where = ["src"]

```

### `config/default_keybindings.toml`

Centralizes keybindings for both the **Artifact Picker** overlay and the **Artifact Detail Viewer** so users can customize navigation, bulk approval, inline previews, and diagram render cycling without modifying application logic.

```toml
[meta]
profile = "default_vim_friendly"
status_bar_hint = "/artifact to review"
quick_open_shortcut = "ctrl+r"

[picker]
scroll_up = ["up", "k"]
scroll_down = ["down", "j"]
switch_button_left = ["left", "h"]
switch_button_right = ["right", "l"]
toggle_preview = ["p"]
approve_item = ["y"]
reject_item = ["n"]
approve_all = ["shift+a"]
reject_all = ["shift+r"]
confirm_action = ["enter"]
close_and_submit = ["escape"]

[detail_viewer]
scroll_up = ["up", "k"]
scroll_down = ["down", "j"]
page_up = ["pageup"]
page_down = ["pagedown"]
jump_top = ["g"]
jump_bottom = ["shift+g"]
toggle_gutter = ["l"]
add_comment = ["c"]
delete_comment = ["d"]
cycle_mermaid_mode = ["m"]
zoom_in = ["ctrl+="]
zoom_out = ["ctrl+-"]
close_viewer = ["escape"]

```

---

## Domain Models & Review State

### `src/ez_finisher/models.py`

Provides strongly typed schemas for artifacts, review statuses (`pending`, `approved`, `rejected`), inline line-level comments, and Mermaid diagram rendering modes (`ascii`, `kitty`, `raw`).

```python
from __future__ import annotations

from enum import Enum
from pathlib import Path
from typing import Literal
from pydantic import BaseModel, Field


class ReviewStatus(str, Enum):
    PENDING = "pending"
    APPROVED = "approved"
    REJECTED = "rejected"


class ArtifactKind(str, Enum):
    CODE = "code"
    PLAN_MARKDOWN = "plan_markdown"
    MEDIA = "media"


class MermaidRenderMode(str, Enum):
    ASCII = "ascii"
    KITTY = "kitty"
    RAW = "raw"


class LineComment(BaseModel):
    line_number: int = Field(..., ge=1)
    body: str = Field(..., min_length=1)
    author: str = Field(default="reviewer")


class ArtifactItem(BaseModel):
    artifact_id: str
    relative_path: str
    kind: ArtifactKind
    status: ReviewStatus = ReviewStatus.PENDING
    content: str = Field(default="")
    proposed_diff: str = Field(default="")
    comments: list[LineComment] = Field(default_factory=list)
    is_new_file: bool = Field(default=False)

    @property
    def is_actionable(self) -> bool:
        return self.kind in {ArtifactKind.CODE, ArtifactKind.PLAN_MARKDOWN}


class ReviewSessionState(BaseModel):
    session_id: str = Field(default="session-alpha-centauri-v2")
    workspace_root: Path = Field(default=Path("."))
    items: list[ArtifactItem] = Field(default_factory=list)
    media_drawer_expanded: bool = Field(default=False)
    mermaid_mode: MermaidRenderMode = Field(default=MermaidRenderMode.ASCII)
    zoom_percent: int = Field(default=100, ge=50, le=250)
    show_line_gutter: bool = Field(default=True)

    @property
    def pending_actionable_count(self) -> int:
        return sum(
            1
            for item in self.items
            if item.is_actionable and item.status == ReviewStatus.PENDING
        )

    def actionable_items(self) -> list[ArtifactItem]:
        return [item for item in self.items if item.is_actionable]

    def media_items(self) -> list[ArtifactItem]:
        return [item for item in self.items if item.kind == ArtifactKind.MEDIA]

```

### `src/ez_finisher/state.py`

Implements state transitions for single-file approval/rejection, bulk approval/rejection (`Shift+A` / `Shift+R`), inline comment creation/deletion, and serialization of review decisions back to the agent thread.

```python
from __future__ import annotations

import json
from pathlib import Path
from .models import (
    ArtifactItem,
    LineComment,
    MermaidRenderMode,
    ReviewSessionState,
    ReviewStatus,
)


class ArtifactReviewController:
    def __init__(self, state: ReviewSessionState) -> None:
        self.state = state

    def set_status(self, artifact_id: str, status: ReviewStatus) -> ArtifactItem | None:
        for item in self.state.items:
            if item.artifact_id == artifact_id:
                item.status = status
                return item
        return None

    def approve_all_pending(self) -> int:
        updated = 0
        for item in self.state.items:
            if item.is_actionable and item.status == ReviewStatus.PENDING:
                item.status = ReviewStatus.APPROVED
                updated += 1
        return updated

    def reject_all_pending(self) -> int:
        updated = 0
        for item in self.state.items:
            if item.is_actionable and item.status == ReviewStatus.PENDING:
                item.status = ReviewStatus.REJECTED
                updated += 1
        return updated

    def upsert_comment(self, artifact_id: str, line_number: int, body: str) -> LineComment | None:
        cleaned = body.strip()
        if not cleaned:
            return None
        for item in self.state.items:
            if item.artifact_id == artifact_id:
                item.comments = [c for c in item.comments if c.line_number != line_number]
                comment = LineComment(line_number=line_number, body=cleaned)
                item.comments.append(comment)
                item.comments.sort(key=lambda c: c.line_number)
                return comment
        return None

    def delete_comment(self, artifact_id: str, line_number: int) -> bool:
        for item in self.state.items:
            if item.artifact_id == artifact_id:
                before = len(item.comments)
                item.comments = [c for c in item.comments if c.line_number != line_number]
                return len(item.comments) < before
        return False

    def cycle_mermaid_mode(self) -> MermaidRenderMode:
        order = [
            MermaidRenderMode.ASCII,
            MermaidRenderMode.KITTY,
            MermaidRenderMode.RAW,
        ]
        idx = order.index(self.state.mermaid_mode)
        self.state.mermaid_mode = order[(idx + 1) % len(order)]
        return self.state.mermaid_mode

    def adjust_zoom(self, delta_percent: int) -> int:
        next_zoom = max(50, min(250, self.state.zoom_percent + delta_percent))
        self.state.zoom_percent = next_zoom
        return next_zoom

    def toggle_media_drawer(self) -> bool:
        self.state.media_drawer_expanded = not self.state.media_drawer_expanded
        return self.state.media_drawer_expanded

    def export_payload(self, output_path: Path | None = None) -> str:
        payload = {
            "session_id": self.state.session_id,
            "decisions": [
                {
                    "artifact_id": item.artifact_id,
                    "relative_path": item.relative_path,
                    "status": item.status.value,
                    "comments": [c.model_dump() for c in item.comments],
                }
                for item in self.state.items
                if item.is_actionable
            ],
        }
        serialized = json.dumps(payload, indent=2)
        if output_path is not None:
            output_path.parent.mkdir(parents=True, exist_ok=True)
            output_path.write_text(serialized, encoding="utf-8")
        return serialized

```

---

## Renderers & Terminal UI Modules

### `src/ez_finisher/renderers/diff_viewer.py`

Handles truncated 12-line quick previews (`p` in the picker) and numbered line formatting with comment badges (`💬`) for the full-screen detail viewer.

```python
from __future__ import annotations

from ..models import ArtifactItem


def build_quick_preview(item: ArtifactItem, max_lines: int = 12, indent: str = "    ") -> str:
    source = item.proposed_diff or item.content
    lines = source.splitlines()
    if not lines:
        return f"{indent}(empty artifact buffer)"
    sliced = lines[:max_lines]
    formatted = [f"{indent}{idx + 1:>3} | {line}" for idx, line in enumerate(sliced)]
    if len(lines) > max_lines:
        formatted.append(f"{indent}... ({len(lines) - max_lines} more lines; press Enter to open)")
    return "\n".join(formatted)


def format_detail_lines(
    item: ArtifactItem,
    start_line: int = 1,
    end_line: int | None = None,
    show_gutter: bool = True,
) -> list[str]:
    lines = item.content.splitlines()
    total = len(lines)
    if total == 0:
        return ["(no content)"]

    lo = max(1, start_line)
    hi = min(total, end_line if end_line is not None else total)
    comment_map = {c.line_number: c.body for c in item.comments}

    rendered: list[str] = []
    for line_no in range(lo, hi + 1):
        text = lines[line_no - 1]
        badge = " 💬" if line_no in comment_map else ""
        if show_gutter:
            rendered.append(f"{line_no:>4}  {text}{badge}")
        else:
            rendered.append(f"{text}{badge}")
        if line_no in comment_map:
            rendered.append(f"      └─ Comment: {comment_map[line_no]}")
    return rendered

```

### `src/ez_finisher/renderers/mermaid_renderer.py`

Supports cycling Mermaid diagrams across `ascii` (default text box art), `kitty` (terminal graphics protocol metadata with zoom scaling), and `raw` (fenced Markdown source).

```python
from __future__ import annotations

import re
from ..models import MermaidRenderMode


MERMAID_BLOCK_PATTERN = re.compile(r"```mermaid\s*(.*?)```", re.DOTALL | re.IGNORECASE)


def extract_mermaid_blocks(markdown_text: str) -> list[str]:
    return [match.group(1).strip() for match in MERMAID_BLOCK_PATTERN.finditer(markdown_text)]


def render_mermaid_diagram(
    diagram_source: str,
    mode: MermaidRenderMode = MermaidRenderMode.ASCII,
    zoom_percent: int = 100,
) -> str:
    cleaned = diagram_source.strip()
    if mode == MermaidRenderMode.RAW:
        return f"```mermaid\n{cleaned}\n```"

    if mode == MermaidRenderMode.KITTY:
        return (
            f"[Kitty Graphics Mode @ {zoom_percent}% zoom]\n"
            f"Payload bytes: {len(cleaned.encode('utf-8'))} | "
            f"Use ctrl+= / ctrl+- to scale inline terminal image"
        )

    # Default ASCII box art representation for universal shell compatibility
    nodes = [line.strip() for line in cleaned.splitlines() if line.strip() and "-->" not in line and not line.strip().startswith("flowchart") and not line.strip().startswith("graph")]
    if not nodes:
        nodes = ["Ingestion Gateway", "Distributed Queue", "Worker Pool", "Columnar Storage"]
    width = max(len(n) for n in nodes) + 4
    top = "┌" + "─" * width + "┐"
    mid = "│" + " " * width + "│"
    bot = "└" + "─" * width + "┘"

    parts: list[str] = []
    for idx, label in enumerate(nodes[:6]):
        padded = f" {label}".ljust(width)
        parts.append(f"{top}\n{mid}\n│{padded}│\n{mid}\n{bot}")
        if idx < len(nodes[:6]) - 1:
            parts.append(" " * (width // 2) + "│\n" + " " * (width // 2) + "▼")
    return "\n".join(parts)

```

### `src/ez_finisher/renderers/media_drawer.py`

Manages visual assets (`.png`, `.jpg`, `.jpeg`, `.webp`, `.svg`, `.mp4`, `.webm`) inside the collapsible **Media** drawer and dispatches OS-native viewers when opened.

```python
from __future__ import annotations

import os
import platform
import subprocess
from pathlib import Path

SUPPORTED_MEDIA_EXTENSIONS = {
    ".png",
    ".jpg",
    ".jpeg",
    ".webp",
    ".svg",
    ".mp4",
    ".webm",
}


def is_media_file(path_str: str) -> bool:
    return Path(path_str).suffix.lower() in SUPPORTED_MEDIA_EXTENSIONS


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

### `src/ez_finisher/ui/picker_overlay.py` & `src/ez_finisher/ui/detail_viewer.py`

Provides rendering helpers for the `/artifact` checklist overlay (with `open`, `approve`, `reject` focus states and collapsible `Media` drawer) and the full-screen detail viewer.

```python
# src/ez_finisher/ui/picker_overlay.py
from __future__ import annotations

from ..models import ReviewSessionState, ReviewStatus

INLINE_ACTIONS = ("open", "approve", "reject")


def status_icon(status: ReviewStatus) -> str:
    if status == ReviewStatus.APPROVED:
        return "[✓ approved]"
    if status == ReviewStatus.REJECTED:
        return "[✗ rejected]"
    return "[ ]"


def render_picker_header(state: ReviewSessionState) -> str:
    total = len(state.items)
    remaining = state.pending_actionable_count
    return (
        f"{total} artifacts · /artifact to review\n"
        f"Action required ({remaining} left)"
    )


def render_picker_rows(
    state: ReviewSessionState,
    selected_index: int = 0,
    focused_action_idx: int = 0,
) -> list[str]:
    rows: list[str] = []
    actionable = state.actionable_items()
    for idx, item in enumerate(actionable):
        pointer = "›" if idx == selected_index else " "
        marker = status_icon(item.status)
        new_tag = "new " if item.is_new_file else ""
        if idx == selected_index:
            buttons = "  ".join(
                f"[{act}]" if b_idx == focused_action_idx else act
                for b_idx, act in enumerate(INLINE_ACTIONS)
            )
            rows.append(f"{pointer} {marker} {new_tag}{item.relative_path}   {buttons}")
        else:
            rows.append(f"{pointer} {marker} {new_tag}{item.relative_path}")

    media = state.media_items()
    if media:
        caret = "▾" if state.media_drawer_expanded else "▸"
        rows.append(f"  {caret} Media ({len(media)} assets)")
        if state.media_drawer_expanded:
            for m_item in media:
                rows.append(f"      • {m_item.relative_path}")
    return rows

```

```python
# src/ez_finisher/ui/detail_viewer.py
from __future__ import annotations

from ..models import ArtifactItem, ReviewSessionState
from ..renderers.diff_viewer import format_detail_lines


def render_detail_header(item: ArtifactItem, state: ReviewSessionState, cursor_line: int) -> str:
    total_lines = max(1, len(item.content.splitlines()))
    pct = min(100, int((cursor_line / total_lines) * 100))
    return (
        f"{item.relative_path}   [{pct}%  L{cursor_line}  1-{min(total_lines, 57)}/{total_lines}] "
        f"| mermaid={state.mermaid_mode.value} zoom={state.zoom_percent}%"
    )


def render_detail_body(item: ArtifactItem, state: ReviewSessionState) -> str:
    lines = format_detail_lines(item, show_gutter=state.show_line_gutter)
    return "\n".join(lines)

```

### `src/ez_finisher/cli.py`

Provides a working CLI entry point with default sample artifacts (`release_notes.md`, `performance_report.md`, `implementation_plan.md`, `data_processor.py`, and a sample diagram asset) so you can run `ez-finisher` immediately or inspect exported review decisions.

```python
from __future__ import annotations

import argparse
from pathlib import Path
from .models import ArtifactItem, ArtifactKind, ReviewSessionState
from .state import ArtifactReviewController
from .ui.picker_overlay import render_picker_header, render_picker_rows


def build_default_session(workspace: Path) -> ReviewSessionState:
    sample_plan = """# Implementation Plan: Alpha-Centauri Telemetry Scaling Engine

## 1. Executive Summary
Migrates synchronous Python ingestion (`data_processor.py`) to an async message-buffered pipeline.

```mermaid
flowchart LR
  Sensor --> Gateway --> MessageQueue --> WorkerPool --> ColumnarStorage

```

"""
items = [
ArtifactItem(
artifact_id="art-01",
relative_path="release_notes.md",
kind=ArtifactKind.PLAN_MARKDOWN,
is_new_file=True,
content="# Release Notes v2.0.0\n- Async telemetry ingestion\n- Dynamic config polling\n",
),
ArtifactItem(
artifact_id="art-02",
relative_path="implementation_plan.md",
kind=ArtifactKind.PLAN_MARKDOWN,
is_new_file=True,
content=sample_plan,
),
ArtifactItem(
artifact_id="art-03",
relative_path="data_processor.py",
kind=ArtifactKind.CODE,
is_new_file=False,
content="import asyncio\n\nasync def ingest_batch(records: list[dict]) -> int:\n    return len(records)\n",
),
ArtifactItem(
artifact_id="art-04",
relative_path="assets/architecture_topology.png",
kind=ArtifactKind.MEDIA,
is_new_file=True,
),
]
return ReviewSessionState(workspace_root=workspace, items=items)

def main() -> None:
parser = argparse.ArgumentParser(prog="ez-finisher", description="Artifact review TUI & state exporter")
parser.add_argument("--workspace", type=Path, default=Path("."), help="Target repository workspace path")
parser.add_argument("--export", type=Path, default=None, help="Optional path to write JSON review decisions")
args = parser.parse_args()

```
state = build_default_session(args.workspace.resolve())
controller = ArtifactReviewController(state)

print(render_picker_header(state))
print("-" * 80)
for row in render_picker_rows(state, selected_index=0, focused_action_idx=0):
    print(row)

if args.export:
    controller.export_payload(args.export)
    print(f"\nExported review state to {args.export}")

```

if **name** == "**main**":
main()

```

---

## Tests (`tests/test_state.py`)

```python
from pathlib import Path
from ez_finisher.cli import build_default_session
from ez_finisher.models import MermaidRenderMode, ReviewStatus
from ez_finisher.state import ArtifactReviewController


def test_bulk_approve_and_comments() -> None:
    state = build_default_session(Path("."))
    controller = ArtifactReviewController(state)

    assert state.pending_actionable_count == 3
    controller.upsert_comment("art-03", 3, "Add backpressure limit for bursts > 10k/s.")
    assert len(state.items[2].comments) == 1

    approved_count = controller.approve_all_pending()
    assert approved_count == 3
    assert state.pending_actionable_count == 0
    assert state.items[0].status == ReviewStatus.APPROVED


def test_mermaid_mode_cycle() -> None:
    state = build_default_session(Path("."))
    controller = ArtifactReviewController(state)

    assert state.mermaid_mode == MermaidRenderMode.ASCII
    assert controller.cycle_mermaid_mode() == MermaidRenderMode.KITTY
    assert controller.cycle_mermaid_mode() == MermaidRenderMode.RAW
    assert controller.cycle_mermaid_mode() == MermaidRenderMode.ASCII

```

---

## Next Steps

### Repository Layout

```text
ez_finisher/
├── .github/
│   └── workflows/
│       └── ci.yml
├── .gitignore
├── pyproject.toml
├── README.md
├── config/
│   └── ez_finisher.example.toml
├── src/
│   └── ez_finisher/
│       ├── __init__.py
│       ├── cli.py
│       ├── config.py
│       └── pipeline.py
└── tests/
    ├── __init__.py
    └── test_pipeline.py

```

---

### Core Files & Scripts

#### `pyproject.toml`

```toml
[build-system]
requires = ["setuptools>=68.0"]
build-backend = "setuptools.build_meta"

[project]
name = "ez-finisher"
version = "0.1.0"
description = "Configurable task completion and post-processing pipeline for ez_finisher workflows."
readme = "README.md"
requires-python = ">=3.10"
dependencies = []

[project.optional-dependencies]
dev = [
    "pytest>=8.0",
]

[project.scripts]
ez-finisher = "ez_finisher.cli:main"

[tool.setuptools.packages.find]
where = ["src"]

```

#### `config/ez_finisher.example.toml`

```toml
[general]
project_name = "placeholder-workspace"
environment = "staging"
dry_run = true

[execution]
max_retries = 3
timeout_seconds = 30
parallel_workers = 4

[paths]
input_dir = "./artifacts/incoming"
output_dir = "./artifacts/completed"
report_path = "./artifacts/summary_report.json"

```

#### `src/ez_finisher/__init__.py`

```python
"""ez_finisher package initialization."""

__version__ = "0.1.0"

```

#### `src/ez_finisher/config.py`

```python
"""Configuration loader with descriptive placeholder defaults."""

from __future__ import annotations

from dataclasses import dataclass
from pathlib import Path
import tomllib


@dataclass
class FinisherConfig:
    project_name: str = "placeholder-workspace"
    environment: str = "staging"
    dry_run: bool = True
    max_retries: int = 3
    timeout_seconds: int = 30
    parallel_workers: int = 4
    input_dir: Path = Path("./artifacts/incoming")
    output_dir: Path = Path("./artifacts/completed")
    report_path: Path = Path("./artifacts/summary_report.json")


def load_config(config_path: Path | None = None) -> FinisherConfig:
    """Load TOML configuration if provided, falling back to safe defaults."""
    cfg = FinisherConfig()
    if config_path is None:
        return cfg

    if not config_path.exists():
        raise FileNotFoundError(f"Configuration file not found: {config_path}")

    with config_path.open("rb") as handle:
        data = tomllib.load(handle)

    general = data.get("general", {})
    execution = data.get("execution", {})
    paths = data.get("paths", {})

    cfg.project_name = str(general.get("project_name", cfg.project_name))
    cfg.environment = str(general.get("environment", cfg.environment))
    cfg.dry_run = bool(general.get("dry_run", cfg.dry_run))

    cfg.max_retries = int(execution.get("max_retries", cfg.max_retries))
    cfg.timeout_seconds = int(execution.get("timeout_seconds", cfg.timeout_seconds))
    cfg.parallel_workers = int(execution.get("parallel_workers", cfg.parallel_workers))

    cfg.input_dir = Path(paths.get("input_dir", cfg.input_dir))
    cfg.output_dir = Path(paths.get("output_dir", cfg.output_dir))
    cfg.report_path = Path(paths.get("report_path", cfg.report_path))
    return cfg

```

#### `src/ez_finisher/pipeline.py`

```python
"""Core finisher pipeline logic."""

from __future__ import annotations

from dataclasses import dataclass, asdict
from datetime import datetime, timezone
import json
from pathlib import Path

from ez_finisher.config import FinisherConfig


@dataclass
class PipelineResult:
    project_name: str
    environment: str
    dry_run: bool
    processed_count: int
    processed_files: list[str]
    generated_at: str


def run_finisher(config: FinisherConfig) -> PipelineResult:
    """Scan incoming artifacts and produce a deterministic completion summary."""
    config.input_dir.mkdir(parents=True, exist_ok=True)
    if not config.dry_run:
        config.output_dir.mkdir(parents=True, exist_ok=True)
        config.report_path.parent.mkdir(parents=True, exist_ok=True)

    candidates = sorted(
        p.name for p in config.input_dir.iterdir() if p.is_file()
    )

    if not config.dry_run:
        for name in candidates:
            src_file = config.input_dir / name
            dst_file = config.output_dir / name
            dst_file.write_bytes(src_file.read_bytes())

    result = PipelineResult(
        project_name=config.project_name,
        environment=config.environment,
        dry_run=config.dry_run,
        processed_count=len(candidates),
        processed_files=candidates,
        generated_at=datetime.now(timezone.utc).isoformat(),
    )

    if not config.dry_run:
        config.report_path.write_text(
            json.dumps(asdict(result), indent=2),
            encoding="utf-8",
        )

    return result

```

#### `src/ez_finisher/cli.py`

```python
"""Command-line entry point for ez_finisher."""

from __future__ import annotations

import argparse
import json
from dataclasses import asdict
from pathlib import Path

from ez_finisher.config import load_config
from ez_finisher.pipeline import run_finisher


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        prog="ez-finisher",
        description="Run the ez_finisher artifact completion pipeline.",
    )
    parser.add_argument(
        "--config",
        type=Path,
        default=None,
        help="Path to a TOML configuration file (uses built-in defaults if omitted).",
    )
    parser.add_argument(
        "--apply",
        action="store_true",
        help="Write output files and summary report (overrides dry_run=true).",
    )
    return parser


def main(argv: list[str] | None = None) -> int:
    parser = build_parser()
    args = parser.parse_args(argv)

    config = load_config(args.config)
    if args.apply:
        config.dry_run = False

    result = run_finisher(config)
    print(json.dumps(asdict(result), indent=2))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())

```

#### `tests/test_pipeline.py`

```python
"""Tests for ez_finisher configuration and pipeline execution."""

from pathlib import Path

from ez_finisher.config import FinisherConfig, load_config
from ez_finisher.pipeline import run_finisher


def test_default_config_is_dry_run() -> None:
    cfg = load_config(None)
    assert cfg.dry_run is True
    assert cfg.project_name == "placeholder-workspace"


def test_pipeline_apply_writes_outputs_and_report(tmp_path: Path) -> None:
    incoming = tmp_path / "incoming"
    outgoing = tmp_path / "outgoing"
    report = tmp_path / "report.json"
    incoming.mkdir()
    (incoming / "sample.txt").write_text("hello finisher", encoding="utf-8")

    cfg = FinisherConfig(
        project_name="test-project",
        environment="ci",
        dry_run=False,
        input_dir=incoming,
        output_dir=outgoing,
        report_path=report,
    )

    result = run_finisher(cfg)
    assert result.processed_count == 1
    assert result.processed_files == ["sample.txt"]
    assert (outgoing / "sample.txt").read_text(encoding="utf-8") == "hello finisher"
    assert report.exists()

```

#### `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install package and dev dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -e ".[dev]"
      - name: Run unit tests
        run: pytest -v

```

#### `.gitignore` & `README.md`

```gitignore
__pycache__/
*.py[cod]
*.egg-info/
build/
dist/
.pytest_cache/
artifacts/

```

```markdown
# ez_finisher

Starter repository for `ez_finisher` with safe dry-run defaults, TOML configuration, and a unit-tested pipeline.

## Quickstart

```bash
pip install -e ".[dev]"
pytest
ez-finisher --config config/ez_finisher.example.toml
ez-finisher --config config/ez_finisher.example.toml --apply

```

```

<ElicitationsGroup message="How would you like to build out this repository next?">
  <Elicitation label="Add async batch workers and retry backoff" query="Update src/ez_finisher/pipeline.py to add concurrent worker execution with exponential retry backoff and unit tests."/>
  <Elicitation label="Adapt to TypeScript/Node instead of Python" query="Convert the ez_finisher repository scaffold into a TypeScript Node.js project with package.json, tsconfig, CLI script, and tests."/>
</ElicitationsGroup>

```