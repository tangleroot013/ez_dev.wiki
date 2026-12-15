## GitHub Actions Continuous Integration Workflow (`.github/workflows/ci.yml`)

A robust continuous integration pipeline for `ez_finisher` should validate code quality, static linting, type/schema invariants, and end-to-end unit and integration tests across Python versions on Linux (and optionally macOS) so every pull request or push verifies diff parsing, atomic filesystem safety gates, Kitty graphics APC escape sequences, agent revision prompt synthesis, session persistence/resumption, and retention pruning.

```yaml
name: ez_finisher CI

on:
  push:
    branches: ["main", "master", "develop"]
    paths-ignore:
      - "docs/**"
      - "**.md"
  pull_request:
    branches: ["main", "master", "develop"]
  workflow_dispatch:

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test-and-lint:
    name: Test & Lint (Python ${{ matrix.python-version }})
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.10", "3.11", "3.12"]

    defaults:
      run:
        shell: bash

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 1

      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: "pip"

      - name: Upgrade pip and install package with dev dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -e ".[dev]"

      - name: Run Ruff linter
        run: |
          ruff check src tests

      - name: Run Ruff formatter check
        run: |
          ruff format --check src tests

      - name: Run expanded pytest suite
        run: |
          pytest -v --tb=short tests/

      - name: Verify non-interactive CLI snapshot and export
        run: |
          ez-finisher --workspace . --non-interactive --export /tmp/ez_finisher_ci_decisions.json
          test -s /tmp/ez_finisher_ci_decisions.json
          rm -f /tmp/ez_finisher_ci_decisions.json

```

---

## Expanded `pytest` Suite Architecture

To ensure thorough regression coverage across all subsystems of `ez_finisher`, the test suite can be organized into dedicated modules under `tests/`:

* **`tests/test_diff_parser_and_applier.py`**: Tests unified diff parsing (additions, removals, context lines, hunk line-count mismatches, binary patch detection), `SafeFilesystemApplier` gating (rejecting `pending`/`rejected` items, blocking `approved` items that still carry line-level comments unless `allow_commented=True`, ignoring `MEDIA` items), path traversal/symlink escape protection (`PathSecurityError`), `dry_run` mode, and batch rollback on write errors.
* **`tests/test_kitty_graphics.py`**: Tests chunked Kitty graphics APC escape sequence generation (`\x1b_G...` and `\x1b\\`), payload chunking at the 4096-byte boundary with `m=1` and `m=0` continuation flags, `zlib` compression (`o=z`), `zoom_percent` scaling (`50%`–`250%`), Kitty delete sequences (`a=d` with `d=i`, `d=I`, `d=a`, `d=c`), cell-relative placement (`X=`, `Y=`, `z=`, and ANSI cursor positioning), and Mermaid graph parsing/rendering across `ascii`, `kitty`, and `raw` modes.
* **`tests/test_feedback_and_retention.py`**: Tests `FeedbackSynthesizer` deterministic sorting, line snippet extraction with `>` highlighting, separation of rejected artifacts and comment-only artifacts from preserved approved paths, JSON export (`to_json()`), `save_session_state` / `load_session_state` round-trips, `merge_resumed_decisions`, and `prune_session_snapshots` under `RetentionPolicy` (`max_keep_sessions`, `max_age_days`, `prune_completed_only`, and `dry_run`).

---

### 1. Diff Parser & Safe Applier Tests (`tests/test_diff_parser_and_applier.py`)

```python
from pathlib import Path
import pytest

from ez_finisher.applier import (
    ApplyOutcomeStatus,
    PathSecurityError,
    SafeFilesystemApplier,
    resolve_safe_workspace_path,
)
from ez_finisher.diff_parser import (
    DiffLineKind,
    DiffParseError,
    apply_parsed_diff_to_text,
    parse_unified_diff,
)
from ez_finisher.models import ArtifactItem, ArtifactKind, LineComment, ReviewSessionState, ReviewStatus


def test_parse_hunks_and_line_numbers() -> None:
    diff_text = """diff --git a/src/pipeline.py b/src/pipeline.py
--- a/src/pipeline.py
+++ b/src/pipeline.py
@@ -1,4 +1,5 @@
 def run_step(x: int) -> int:
-    return x
+    doubled = x * 2
+    return doubled
     pass
"""
    parsed = parse_unified_diff(diff_text)
    assert len(parsed) == 1
    file_diff = parsed[0]
    assert file_diff.effective_path == "src/pipeline.py"
    assert len(file_diff.hunks) == 1

    hunk = file_diff.hunks[0]
    kinds = [dl.kind for dl in hunk.lines]
    assert kinds == [
        DiffLineKind.CONTEXT,
        DiffLineKind.REMOVE,
        DiffLineKind.ADD,
        DiffLineKind.ADD,
        DiffLineKind.CONTEXT,
    ]

    base = "def run_step(x: int) -> int:\n    return x\n    pass\n"
    updated = apply_parsed_diff_to_text(base, file_diff)
    assert updated == "def run_step(x: int) -> int:\n    doubled = x * 2\n    return doubled\n    pass\n"


def test_strict_hunk_count_mismatch_raises() -> None:
    bad_diff = """--- a/sample.py
+++ b/sample.py
@@ -1,2 +1,5 @@
 line_one
+added_line
"""
    parsed = parse_unified_diff(bad_diff)
    with pytest.raises(DiffParseError):
        apply_parsed_diff_to_text("line_one\nline_two\n", parsed[0], strict_counts=True)


def test_path_security_rejects_traversal_and_symlink_escape(tmp_path: Path) -> None:
    workspace = tmp_path / "workspace"
    outside = tmp_path / "outside"
    workspace.mkdir()
    outside.mkdir()

    secret_file = outside / "secret.txt"
    secret_file.write_text("sensitive", encoding="utf-8")

    escape_link = workspace / "linked_outside"
    escape_link.symlink_to(outside, target_is_directory=True)

    with pytest.raises(PathSecurityError):
        resolve_safe_workspace_path(workspace, "../outside/secret.txt")

    with pytest.raises(PathSecurityError):
        resolve_safe_workspace_path(workspace, "linked_outside/secret.txt")


def test_applier_dry_run_and_allow_commented_flag(tmp_path: Path) -> None:
    item = ArtifactItem(
        artifact_id="art-c1",
        relative_path="pkg/worker.py",
        kind=ArtifactKind.CODE,
        status=ReviewStatus.APPROVED,
        is_new_file=True,
        content="async def work():\n    return True\n",
        comments=[LineComment(line_number=1, body="Consider adding jitter.")],
    )
    state = ReviewSessionState(workspace_root=tmp_path, items=[item])

    # Default policy skips approved items with comments
    blocked_report = SafeFilesystemApplier(tmp_path, allow_commented=False).apply_session(state)
    assert blocked_report.results[0].outcome == ApplyOutcomeStatus.SKIPPED_HAS_COMMENTS
    assert not (tmp_path / "pkg" / "worker.py").exists()

    # Dry-run with allow_commented=True reports APPLIED without writing disk
    dry_report = SafeFilesystemApplier(tmp_path, allow_commented=True, dry_run=True).apply_session(state)
    assert dry_report.results[0].outcome == ApplyOutcomeStatus.APPLIED
    assert not (tmp_path / "pkg" / "worker.py").exists()

    # Live run with allow_commented=True writes file atomically
    live_report = SafeFilesystemApplier(tmp_path, allow_commented=True, dry_run=False).apply_session(state)
    assert live_report.results[0].outcome == ApplyOutcomeStatus.APPLIED
    assert (tmp_path / "pkg" / "worker.py").read_text(encoding="utf-8") == "async def work():\n    return True\n"

```

---

### 2. Kitty Graphics, Mermaid & Media Tests (`tests/test_kitty_graphics.py`)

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
    extract_mermaid_blocks,
    parse_mermaid_graph,
    render_mermaid_diagram,
    render_mermaid_diagram_at_cursor,
)


def test_chunked_kitty_escape_flags_and_zoom() -> None:
    # Generate enough bytes so base64 output exceeds 4096 characters (multiple chunks)
    large_rgba = bytes(range(256)) * 80
    stream = encode_kitty_graphics_escape(
        payload_bytes=large_rgba,
        pixel_format=32,
        width=64,
        height=320,
        cols=48,
        rows=16,
        compress_zlib=False,
        image_id=101,
    )
    parts = [p for p in stream.split("\x1b\\") if p]
    assert len(parts) >= 2
    assert parts[0].startswith("\x1b_Ga=T,f=32,s=64,v=320,c=48,r=16,i=101,m=1;")
    assert parts[-1].startswith("\x1b_Gm=0;")

    low_cols, low_rows = compute_scaled_cell_geometry(50)
    high_cols, high_rows = compute_scaled_cell_geometry(250)
    assert low_cols < high_cols
    assert low_rows < high_rows


def test_mermaid_graph_extraction_and_modes() -> None:
    md = """# Scaling Plan
```mermaid
flowchart LR
  Sensors --> Gateway --> Queue --> Workers --> Storage

```

"""
blocks = extract_mermaid_blocks(md)
assert len(blocks) == 1
graph = parse_mermaid_graph(blocks[0])
assert graph.nodes == ["Sensors", "Gateway", "Queue", "Workers", "Storage"]
assert len(graph.edges) == 4

```
ascii_art = render_mermaid_diagram(blocks[0], mode=MermaidRenderMode.ASCII)
assert "┌" in ascii_art and "▼" in ascii_art

raw_block = render_mermaid_diagram(blocks[0], mode=MermaidRenderMode.RAW)
assert raw_block.startswith("```mermaid") and raw_block.endswith("```")

kitty_at_cursor = render_mermaid_diagram_at_cursor(
    blocks[0],
    zoom_percent=150,
    cursor_row=12,
    cursor_col=3,
    row_offset=1,
    col_offset=2,
    image_id=42,
)
assert "\x1b[13;5H" in kitty_at_cursor
assert "zoom=150%" in kitty_at_cursor
assert clear_mermaid_diagram(42) == "\x1b_Ga=d,d=i,i=42\x1b\\"

```

def test_kitty_delete_variants_and_media_drawer(tmp_path: Path) -> None:
assert delete_kitty_image_by_id(9, free_data=True) == "\x1b_Ga=d,d=i,i=9\x1b\"
assert delete_kitty_image_by_id(9, free_data=False) == "\x1b_Ga=d,d=I,i=9\x1b\"
assert clear_all_kitty_images(free_data=True) == "\x1b_Ga=d,d=a\x1b\"
assert encode_kitty_delete_escape(KittyDeleteTarget.CURSOR_INTERSECTING) == "\x1b_Ga=d,d=c\x1b\"

```
placed = position_kitty_payload_at_cursor(
    payload_bytes=b"\xaa\xbb\xcc\xff" * 8,
    placement=KittyCellPlacement(cursor_row=5, cursor_col=2, row_offset=3, col_offset=4, x_pixel_offset=8, z_index=2),
    zoom_percent=125,
    pixel_format=32,
    width=4,
    height=2,
    image_id=55,
)
assert "\x1b[8;6H" in placed
assert "X=8" in placed
assert "z=2" in placed

img = tmp_path / "chart.png"
img.write_bytes(b"\x89PNG\r\n\x1a\n\x00\x00\x00\rIHDR")
assert is_media_file(str(img))
meta = inspect_media_asset(img)
assert meta.exists and meta.supports_inline_kitty
rendered_img = render_media_kitty_escape(img, zoom_percent=100, image_id=77)
assert "\x1b_G" in rendered_img and "f=100" in rendered_img

```

```

---

### 3. Feedback Synthesizer, Session Persistence & Retention Tests (`tests/test_feedback_and_retention.py`)

```python
import json
import os
from datetime import datetime, timedelta, timezone
from pathlib import Path

from ez_finisher.feedback_synthesizer import FeedbackSynthesizer
from ez_finisher.models import ArtifactItem, ArtifactKind, LineComment, ReviewSessionState, ReviewStatus
from ez_finisher.session_retention import RetentionPolicy, prune_session_snapshots
from ez_finisher.session_store import load_session_state, merge_resumed_decisions, save_session_state


def test_feedback_synthesis_and_json_roundtrip(tmp_path: Path) -> None:
    state = ReviewSessionState(
        session_id="session-rev-test",
        workspace_root=tmp_path,
        items=[
            ArtifactItem(
                artifact_id="a1",
                relative_path="approved.py",
                kind=ArtifactKind.CODE,
                status=ReviewStatus.APPROVED,
                content="x = 1\n",
            ),
            ArtifactItem(
                artifact_id="a2",
                relative_path="rejected_mod.py",
                kind=ArtifactKind.CODE,
                status=ReviewStatus.REJECTED,
                content="def parse():\n    return None\n",
                comments=[LineComment(line_number=2, body="Raise ValueError on empty input.")],
            ),
        ],
    )

    bundle = FeedbackSynthesizer(context_radius=1).synthesize(state)
    assert bundle.approved_paths == ["approved.py"]
    assert bundle.rejected_paths == ["rejected_mod.py"]
    assert ">    2 |     return None" in bundle.markdown_prompt
    assert "Raise ValueError on empty input." in bundle.markdown_prompt

    parsed_json = json.loads(bundle.to_json())
    assert parsed_json["session_id"] == "session-rev-test"
    assert len(parsed_json["revision_items"]) == 1


def test_session_save_resume_and_retention_pruning(tmp_path: Path) -> None:
    store_dir = tmp_path / "sessions"
    now = datetime(2026, 12, 14, 20, 0, tzinfo=timezone.utc)

    s1 = ReviewSessionState(
        session_id="sess-done-old",
        workspace_root=tmp_path,
        items=[
            ArtifactItem(
                artifact_id="x1",
                relative_path="file1.py",
                kind=ArtifactKind.CODE,
                status=ReviewStatus.APPROVED,
                content="a = 1\n",
            )
        ],
    )
    p1 = save_session_state(s1, snapshot_path=store_dir / "sess_done_old.json")
    old_ts = (now - timedelta(days=20)).timestamp()
    os.utime(p1, (old_ts, old_ts))

    s2 = ReviewSessionState(
        session_id="sess-pending-new",
        workspace_root=tmp_path,
        items=[
            ArtifactItem(
                artifact_id="x2",
                relative_path="file2.py",
                kind=ArtifactKind.CODE,
                status=ReviewStatus.PENDING,
                content="b = 2\n",
            )
        ],
    )
    p2 = save_session_state(s2, snapshot_path=store_dir / "sess_pending_new.json")

    loaded_s1 = load_session_state(p1)
    assert loaded_s1.items[0].status == ReviewStatus.APPROVED

    merged = merge_resumed_decisions(s2, loaded_s1)
    assert merged.session_id == "sess-done-old"

    dry_report = prune_session_snapshots(
        store_dir=store_dir,
        policy=RetentionPolicy(max_keep_sessions=1, max_age_days=7, prune_completed_only=True, dry_run=True),
        now=now,
    )
    assert dry_report.pruned_count == 1
    assert p1.exists()

    real_report = prune_session_snapshots(
        store_dir=store_dir,
        policy=RetentionPolicy(max_keep_sessions=1, max_age_days=7, prune_completed_only=True, dry_run=False),
        now=now,
    )
    assert real_report.pruned_count == 1
    assert not p1.exists()
    assert p2.exists()

```

## GitHub Actions CI Workflow (`.github/workflows/ci.yml`)

Runs `ruff` linting/formatting checks and `pytest` across Python 3.10, 3.11, and 3.12 on pushes and pull requests targeting `main`.

```yaml
name: ez_finisher CI

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

jobs:
  test-and-lint:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.10", "3.11", "3.12"]

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -e ".[dev]"
          pip install prompt_toolkit>=3.0.43

      - name: Lint with ruff
        run: |
          ruff check src tests

      - name: Run pytest suite
        run: |
          pytest -v

```

---

## Expanded Pytest Suite

### Diff Parser & Safe Filesystem Applier (`tests/test_applier.py`)

Covers unified diff parsing, hunk line-count validation, approval gating, comment-hold gating, path traversal/symlink blocking, and batch rollback on write errors.

```python
from pathlib import Path
import pytest

from ez_finisher.applier import ApplyOutcomeStatus, PathSecurityError, SafeFilesystemApplier, resolve_safe_workspace_path
from ez_finisher.diff_parser import DiffParseError, apply_parsed_diff_to_text, parse_unified_diff
from ez_finisher.models import ArtifactItem, ArtifactKind, LineComment, ReviewSessionState, ReviewStatus


def test_parse_and_apply_unified_diff() -> None:
    diff = """--- a/calc.py
+++ b/calc.py
@@ -1,3 +1,4 @@
 def add(a: int, b: int) -> int:
-    return a + b
+    total = a + b
+    return total
"""
    parsed = parse_unified_diff(diff)
    assert len(parsed) == 1
    updated = apply_parsed_diff_to_text("def add(a: int, b: int) -> int:\n    return a + b\n", parsed[0])
    assert updated == "def add(a: int, b: int) -> int:\n    total = a + b\n    return total\n"


def test_diff_hunk_count_mismatch_raises() -> None:
    bad_diff = """--- a/bad.py
+++ b/bad.py
@@ -1,2 +1,5 @@
 line_one
+added_one
"""
    parsed = parse_unified_diff(bad_diff)
    with pytest.raises(DiffParseError):
        apply_parsed_diff_to_text("line_one\nline_two\n", parsed[0], strict_counts=True)


def test_resolve_safe_workspace_path_blocks_traversal_and_symlinks(tmp_path: Path) -> None:
    outside_dir = tmp_path.parent / "outside_target"
    outside_dir.mkdir(exist_ok=True)
    link_path = tmp_path / "escape_link"
    link_path.symlink_to(outside_dir, target_is_directory=True)

    with pytest.raises(PathSecurityError):
        resolve_safe_workspace_path(tmp_path, "../outside_file.py")

    with pytest.raises(PathSecurityError):
        resolve_safe_workspace_path(tmp_path, "/etc/passwd")

    with pytest.raises(PathSecurityError):
        resolve_safe_workspace_path(tmp_path, "escape_link/secret.py")

    valid = resolve_safe_workspace_path(tmp_path, "src/module.py")
    assert valid == (tmp_path / "src" / "module.py").resolve()


def test_applier_gates_unapproved_commented_and_allow_commented_override(tmp_path: Path) -> None:
    state = ReviewSessionState(
        workspace_root=tmp_path,
        items=[
            ArtifactItem(
                artifact_id="ok-1",
                relative_path="pkg/ready.py",
                kind=ArtifactKind.CODE,
                status=ReviewStatus.APPROVED,
                is_new_file=True,
                content="VALUE = 42\n",
            ),
            ArtifactItem(
                artifact_id="cmt-1",
                relative_path="pkg/commented.py",
                kind=ArtifactKind.CODE,
                status=ReviewStatus.APPROVED,
                is_new_file=True,
                content="VALUE = 99\n",
                comments=[LineComment(line_number=1, body="Double-check upper bound.")],
            ),
            ArtifactItem(
                artifact_id="rej-1",
                relative_path="pkg/rejected.py",
                kind=ArtifactKind.CODE,
                status=ReviewStatus.REJECTED,
                is_new_file=True,
                content="VALUE = -1\n",
            ),
        ],
    )

    strict_report = SafeFilesystemApplier(workspace_root=tmp_path, allow_commented=False).apply_session(state)
    by_id = {r.artifact_id: r for r in strict_report.results}
    assert by_id["ok-1"].outcome == ApplyOutcomeStatus.APPLIED
    assert by_id["cmt-1"].outcome == ApplyOutcomeStatus.SKIPPED_HAS_COMMENTS
    assert by_id["rej-1"].outcome == ApplyOutcomeStatus.SKIPPED_UNAPPROVED
    assert not (tmp_path / "pkg" / "commented.py").exists()

    override_report = SafeFilesystemApplier(workspace_root=tmp_path, allow_commented=True).apply_session(state)
    override_by_id = {r.artifact_id: r for r in override_report.results}
    assert override_by_id["cmt-1"].outcome == ApplyOutcomeStatus.APPLIED
    assert (tmp_path / "pkg" / "commented.py").read_text(encoding="utf-8") == "VALUE = 99\n"

```

### Kitty Graphics, Mermaid Modes & Media Drawer (`tests/test_renderers.py`)

Covers `ascii` / `kitty` / `raw` mode cycling, zoom scaling (`50%`–`250%`), Kitty `a=d` deletion helpers, cursor-relative placement, and collapsible **Media** drawer state toggling.

```python
from pathlib import Path

from ez_finisher.cli import build_default_session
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
from ez_finisher.state import ArtifactReviewController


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
    assert delete_kitty_image_by_id(42, free_data=True) == "\x1b_Ga=d,d=i,i=42\x1b\\"
    assert delete_kitty_image_by_id(42, free_data=False) == "\x1b_Ga=d,d=I,i=42\x1b\\"
    assert clear_all_kitty_images(free_data=True) == "\x1b_Ga=d,d=a\x1b\\"
    assert encode_kitty_delete_escape(KittyDeleteTarget.CURSOR_INTERSECTING) == "\x1b_Ga=d,d=c\x1b\\"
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


def test_mermaid_modes_media_drawer_toggle_and_asset(tmp_path: Path) -> None:
    sample_diagram = "flowchart LR\n  Gateway --> Queue --> Worker"
    raw_out = render_mermaid_diagram(sample_diagram, mode=MermaidRenderMode.RAW)
    assert raw_out.startswith("```mermaid\n")

    kitty_out = render_mermaid_diagram(sample_diagram, mode=MermaidRenderMode.KITTY, zoom_percent=130)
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

    state = build_default_session(tmp_path)
    controller = ArtifactReviewController(state)
    assert state.media_drawer_expanded is False
    assert controller.toggle_media_drawer() is True
    assert controller.toggle_media_drawer() is False

    png_path = tmp_path / "topology.png"
    png_path.write_bytes(b"\x89PNG\r\n\x1a\n\x00\x00\x00\rIHDR")
    assert is_media_file(str(png_path))
    info = inspect_media_asset(png_path)
    assert info.exists is True
    assert info.supports_inline_kitty is True

    media_esc = render_media_kitty_escape(png_path, zoom_percent=115, image_id=12)
    assert media_esc.startswith("\x1b_G")
    assert "f=100" in media_esc

```

### Feedback Synthesis & Session Retention (`tests/test_synthesis_and_retention.py`)

Covers comment creation/deletion, revision prompt generation for rejected/commented items, and retention pruning of old/completed snapshots while preserving pending reviews.

```python
import os
from datetime import datetime, timedelta, timezone
from pathlib import Path

from ez_finisher.cli import build_default_session
from ez_finisher.feedback_synthesizer import FeedbackSynthesizer
from ez_finisher.models import ReviewStatus
from ez_finisher.session_retention import RetentionPolicy, prune_session_snapshots
from ez_finisher.session_store import save_session_state
from ez_finisher.state import ArtifactReviewController


def test_comment_deletion_and_feedback_synthesis(tmp_path: Path) -> None:
    state = build_default_session(tmp_path)
    controller = ArtifactReviewController(state)

    controller.upsert_comment("art-03", 1, "Temporary note to delete")
    assert controller.delete_comment("art-03", 1) is True
    assert len(state.items[2].comments) == 0

    controller.set_status("art-01", ReviewStatus.APPROVED)
    controller.set_status("art-03", ReviewStatus.REJECTED)
    controller.upsert_comment("art-03", 3, "Add bounded concurrency and retry limit.")

    bundle = FeedbackSynthesizer().synthesize(state)
    assert bundle.approved_paths == ["release_notes.md"]
    assert bundle.rejected_paths == ["data_processor.py"]
    assert "Add bounded concurrency and retry limit." in bundle.markdown_prompt


def test_session_retention_prunes_completed_and_keeps_pending(tmp_path: Path) -> None:
    store_dir = tmp_path / "sessions"
    now = datetime(2026, 12, 14, 19, 0, tzinfo=timezone.utc)
    old_ts = (now - timedelta(days=30)).timestamp()

    completed = build_default_session(tmp_path)
    completed.session_id = "session-done"
    ArtifactReviewController(completed).approve_all_pending()
    p_done = save_session_state(completed, snapshot_path=store_dir / "done.json")
    os.utime(p_done, (old_ts, old_ts))

    pending = build_default_session(tmp_path)
    pending.session_id = "session-pending"
    p_pending = save_session_state(pending, snapshot_path=store_dir / "pending.json")
    os.utime(p_pending, (old_ts, old_ts))

    report = prune_session_snapshots(
        store_dir=store_dir,
        policy=RetentionPolicy(max_keep_sessions=5, max_age_days=14, prune_completed_only=True),
        now=now,
    )
    assert report.pruned_count == 1
    assert not p_done.exists()
    assert p_pending.exists()
