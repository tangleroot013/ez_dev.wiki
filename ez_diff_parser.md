## Git Diff Parser & Safe Filesystem Applier Architecture

To turn interactive review decisions into safe local filesystem changes, `ez_finisher` separates **diff parsing** from **filesystem mutation**. A dedicated diff parser validates unified diff headers, hunk line counts, and path safety before any file is written, while a transactional applier enforces strict gating rules:

1. **Approval Gating (`ReviewStatus.APPROVED`)**: Artifacts marked `pending` or `rejected` are never applied to the working tree.
2. **Comment-Hold Gating**: Even if an artifact has an `approved` status, any unresolved line-level comments (`len(item.comments) > 0`) block automatic application unless explicitly overridden, preventing accidental writes of code that still has review feedback attached.
3. **Path Traversal & Symlink Containment**: Every target path is resolved relative to `workspace_root` and verified via `Path.is_relative_to(...)` and symlink inspection so malformed or malicious diff paths (`../../etc/passwd`, absolute paths, or symlink escapes) are rejected before touching disk.
4. **Atomic Staging & Rollback**: Approved modifications are written via temporary files in the target parent directory and atomically swapped with `os.replace(...)`, with rollback snapshots recorded in memory if a multi-file batch encounters an I/O error partway through.

---

## Unified Diff Parser (`src/ez_finisher/diff_parser.py`)

Parses standard unified diffs (`--- a/...`, `+++ b/...`, `@@ -old_start,old_count +new_start,new_count @@`), extracts structured `DiffHunk` and `ParsedFileDiff` objects, verifies hunk line-count invariants, and reconstructs target file contents cleanly from either a base file or an empty buffer for new files.

```python
from __future__ import annotations

import re
from dataclasses import dataclass, field
from enum import Enum
from pathlib import PurePosixPath


class DiffLineKind(str, Enum):
    CONTEXT = "context"
    ADD = "add"
    REMOVE = "remove"


@dataclass
class DiffLine:
    kind: DiffLineKind
    content: str
    old_line_no: int | None = None
    new_line_no: int | None = None


@dataclass
class DiffHunk:
    old_start: int
    old_count: int
    new_start: int
    new_count: int
    section_header: str = ""
    lines: list[DiffLine] = field(default_factory=list)


@dataclass
class ParsedFileDiff:
    old_path: str | None
    new_path: str | None
    is_new_file: bool = False
    is_deleted_file: bool = False
    is_binary: bool = False
    hunks: list[DiffHunk] = field(default_factory=list)

    @property
    def effective_path(self) -> str | None:
        if self.is_deleted_file:
            return self.old_path
        return self.new_path or self.old_path


HUNK_HEADER_RE = re.compile(
    r"^@@\s+-(?P<old_start>\d+)(?:,(?P<old_count>\d+))?\s+\+(?P<new_start>\d+)(?:,(?P<new_count>\d+))?\s+@@(?P<section>.*)$"
)


class DiffParseError(ValueError):
    """Raised when a unified diff is malformed or violates hunk counts."""


def _normalize_diff_path(raw_path: str) -> str | None:
    token = raw_path.strip().split("\t", 1)[0].strip()
    if token == "/dev/null":
        return None
    if token.startswith("a/") or token.startswith("b/"):
        token = token[2:]
    normalized = PurePosixPath(token).as_posix()
    return normalized


def parse_unified_diff(diff_text: str) -> list[ParsedFileDiff]:
    """Parse one or more file sections from a unified diff string."""
    files: list[ParsedFileDiff] = []
    current_file: ParsedFileDiff | None = None
    current_hunk: DiffHunk | None = None
    old_cursor = 0
    new_cursor = 0

    lines = diff_text.splitlines()
    idx = 0
    while idx < len(lines):
        line = lines[idx]

        if line.startswith("diff --git "):
            if current_file is not None:
                files.append(current_file)
            current_file = ParsedFileDiff(old_path=None, new_path=None)
            current_hunk = None
            idx += 1
            continue

        if line.startswith("--- "):
            if current_file is None or (current_file.old_path is not None and current_file.hunks):
                if current_file is not None:
                    files.append(current_file)
                current_file = ParsedFileDiff(old_path=None, new_path=None)
                current_hunk = None
            parsed_old = _normalize_diff_path(line[4:])
            current_file.old_path = parsed_old
            if parsed_old is None:
                current_file.is_new_file = True
            idx += 1
            continue

        if line.startswith("+++ "):
            if current_file is None:
                current_file = ParsedFileDiff(old_path=None, new_path=None)
            parsed_new = _normalize_diff_path(line[4:])
            current_file.new_path = parsed_new
            if parsed_new is None:
                current_file.is_deleted_file = True
            idx += 1
            continue

        if line.startswith("GIT binary patch") or line.startswith("Binary files "):
            if current_file is None:
                current_file = ParsedFileDiff(old_path=None, new_path=None)
            current_file.is_binary = True
            current_hunk = None
            idx += 1
            continue

        hunk_match = HUNK_HEADER_RE.match(line)
        if hunk_match:
            if current_file is None:
                current_file = ParsedFileDiff(old_path=None, new_path=None)
            old_start = int(hunk_match.group("old_start"))
            old_count = int(hunk_match.group("old_count") or "1")
            new_start = int(hunk_match.group("new_start"))
            new_count = int(hunk_match.group("new_count") or "1")
            section = hunk_match.group("section").strip()

            current_hunk = DiffHunk(
                old_start=old_start,
                old_count=old_count,
                new_start=new_start,
                new_count=new_count,
                section_header=section,
            )
            current_file.hunks.append(current_hunk)
            old_cursor = old_start
            new_cursor = new_start
            idx += 1
            continue

        if current_hunk is not None:
            if line.startswith("+"):
                current_hunk.lines.append(
                    DiffLine(
                        kind=DiffLineKind.ADD,
                        content=line[1:],
                        old_line_no=None,
                        new_line_no=new_cursor,
                    )
                )
                new_cursor += 1
            elif line.startswith("-"):
                current_hunk.lines.append(
                    DiffLine(
                        kind=DiffLineKind.REMOVE,
                        content=line[1:],
                        old_line_no=old_cursor,
                        new_line_no=None,
                    )
                )
                old_cursor += 1
            elif line.startswith(" "):
                current_hunk.lines.append(
                    DiffLine(
                        kind=DiffLineKind.CONTEXT,
                        content=line[1:],
                        old_line_no=old_cursor,
                        new_line_no=new_cursor,
                    )
                )
                old_cursor += 1
                new_cursor += 1
            elif line.startswith("\\ No newline at end of file"):
                pass
            else:
                # End of current hunk if trailing non-diff text appears
                current_hunk = None

        idx += 1

    if current_file is not None:
        files.append(current_file)

    return files


def apply_parsed_diff_to_text(base_text: str, parsed_diff: ParsedFileDiff, strict_counts: bool = True) -> str:
    """Apply a single ParsedFileDiff onto base_text and return the resulting string."""
    if parsed_diff.is_binary:
        raise DiffParseError("Binary diff patches cannot be textually merged.")
    if parsed_diff.is_deleted_file:
        return ""
    if not parsed_diff.hunks:
        return base_text

    had_trailing_newline = base_text.endswith("\n")
    source_lines = base_text.splitlines()
    result_lines: list[str] = []
    source_idx = 0

    for hunk in parsed_diff.hunks:
        if strict_counts:
            actual_old = sum(1 for dl in hunk.lines if dl.kind in {DiffLineKind.CONTEXT, DiffLineKind.REMOVE})
            actual_new = sum(1 for dl in hunk.lines if dl.kind in {DiffLineKind.CONTEXT, DiffLineKind.ADD})
            if actual_old != hunk.old_count or actual_new != hunk.new_count:
                raise DiffParseError(
                    f"Hunk line count mismatch at @@ -{hunk.old_start},{hunk.old_count} +{hunk.new_start},{hunk.new_count} @@: "
                    f"saw old={actual_old}, new={actual_new}"
                )

        target_start_idx = max(0, hunk.old_start - 1) if hunk.old_start > 0 else 0
        if target_start_idx > len(source_lines):
            raise DiffParseError(
                f"Hunk starts at line {hunk.old_start}, exceeding base file length ({len(source_lines)} lines)."
            )

        while source_idx < target_start_idx and source_idx < len(source_lines):
            result_lines.append(source_lines[source_idx])
            source_idx += 1

        for dl in hunk.lines:
            if dl.kind == DiffLineKind.CONTEXT:
                if source_idx < len(source_lines):
                    if strict_counts and source_lines[source_idx] != dl.content:
                        raise DiffParseError(
                            f"Context mismatch at line {source_idx + 1}: expected {dl.content!r}, got {source_lines[source_idx]!r}"
                        )
                    result_lines.append(source_lines[source_idx])
                    source_idx += 1
                else:
                    result_lines.append(dl.content)
            elif dl.kind == DiffLineKind.REMOVE:
                if strict_counts and source_idx < len(source_lines) and source_lines[source_idx] != dl.content:
                    raise DiffParseError(
                        f"Removal line mismatch at line {source_idx + 1}: expected {dl.content!r}, got {source_lines[source_idx]!r}"
                    )
                source_idx += 1
            elif dl.kind == DiffLineKind.ADD:
                result_lines.append(dl.content)

    while source_idx < len(source_lines):
        result_lines.append(source_lines[source_idx])
        source_idx += 1

    if not result_lines:
        return ""
    output = "\n".join(result_lines)
    if had_trailing_newline or parsed_diff.is_new_file:
        output += "\n"
    return output

```

---

## Safe Filesystem Applier (`src/ez_finisher/applier.py`)

Enforces review gating, path containment, symlink checks, and atomic staging when applying approved artifacts from a `ReviewSessionState`. Any artifact that is not `approved` or still carries `comments` (unless `allow_commented=True`) is skipped with a structured reason rather than written.

```python
from __future__ import annotations

import os
import tempfile
from dataclasses import dataclass, field
from enum import Enum
from pathlib import Path, PurePosixPath

from .diff_parser import DiffParseError, apply_parsed_diff_to_text, parse_unified_diff
from .models import ArtifactItem, ArtifactKind, ReviewSessionState, ReviewStatus


class ApplyOutcomeStatus(str, Enum):
    APPLIED = "applied"
    SKIPPED_UNAPPROVED = "skipped_unapproved"
    SKIPPED_HAS_COMMENTS = "skipped_has_comments"
    SKIPPED_MEDIA = "skipped_media"
    FAILED_SECURITY = "failed_security"
    FAILED_DIFF = "failed_diff"
    FAILED_IO = "failed_io"


@dataclass
class ApplyItemResult:
    artifact_id: str
    relative_path: str
    outcome: ApplyOutcomeStatus
    message: str
    resolved_target: Path | None = None


@dataclass
class ApplyReport:
    workspace_root: Path
    dry_run: bool = False
    results: list[ApplyItemResult] = field(default_factory=list)

    @property
    def applied_count(self) -> int:
        return sum(1 for r in self.results if r.outcome == ApplyOutcomeStatus.APPLIED)

    @property
    def skipped_count(self) -> int:
        return sum(
            1
            for r in self.results
            if r.outcome
            in {
                ApplyOutcomeStatus.SKIPPED_UNAPPROVED,
                ApplyOutcomeStatus.SKIPPED_HAS_COMMENTS,
                ApplyOutcomeStatus.SKIPPED_MEDIA,
            }
        )

    @property
    def failed_count(self) -> int:
        return sum(
            1
            for r in self.results
            if r.outcome
            in {
                ApplyOutcomeStatus.FAILED_SECURITY,
                ApplyOutcomeStatus.FAILED_DIFF,
                ApplyOutcomeStatus.FAILED_IO,
            }
        )


class PathSecurityError(ValueError):
    """Raised when an artifact path attempts directory traversal or symlink escape."""


def resolve_safe_workspace_path(workspace_root: Path, relative_path: str) -> Path:
    """Resolve relative_path inside workspace_root and reject traversal or symlink escapes."""
    root = workspace_root.resolve()
    posix_path = PurePosixPath(relative_path)

    if posix_path.is_absolute() or relative_path.startswith(("/", "\\")):
        raise PathSecurityError(f"Absolute paths are forbidden: {relative_path!r}")

    if ".." in posix_path.parts:
        raise PathSecurityError(f"Parent traversal ('..') is forbidden: {relative_path!r}")

    candidate = root / Path(*posix_path.parts)

    # Walk existing ancestor components to catch symlink escapes before resolution
    probe = root
    for part in posix_path.parts:
        probe = probe / part
        if probe.is_symlink():
            target = probe.resolve()
            if not target.is_relative_to(root):
                raise PathSecurityError(f"Symlink escape detected at {probe} -> {target}")

    resolved = candidate.resolve()
    if not resolved.is_relative_to(root) or resolved == root:
        raise PathSecurityError(f"Resolved path {resolved} escapes workspace root {root}")

    return resolved


class SafeFilesystemApplier:
    """Applies approved, comment-free artifacts to the workspace using atomic writes."""

    def __init__(
        self,
        workspace_root: Path,
        allow_commented: bool = False,
        strict_diff_counts: bool = True,
        dry_run: bool = False,
    ) -> None:
        self.workspace_root = workspace_root.resolve()
        self.allow_commented = allow_commented
        self.strict_diff_counts = strict_diff_counts
        self.dry_run = dry_run

    def _compute_target_content(self, item: ArtifactItem, target_path: Path) -> str:
        if item.proposed_diff.strip():
            parsed_list = parse_unified_diff(item.proposed_diff)
            if parsed_list:
                base_text = (
                    ""
                    if item.is_new_file or not target_path.exists()
                    else target_path.read_text(encoding="utf-8")
                )
                return apply_parsed_diff_to_text(
                    base_text=base_text,
                    parsed_diff=parsed_list[0],
                    strict_counts=self.strict_diff_counts,
                )
        return item.content

    def _atomic_write_text(self, target_path: Path, content: str) -> None:
        target_path.parent.mkdir(parents=True, exist_ok=True)
        fd, temp_name = tempfile.mkstemp(
            prefix=".ez_finisher_tmp_",
            suffix=".tmp",
            dir=str(target_path.parent),
        )
        temp_path = Path(temp_name)
        try:
            with os.fdopen(fd, "w", encoding="utf-8", newline="") as handle:
                handle.write(content)
                handle.flush()
                os.fsync(handle.fileno())
            os.replace(str(temp_path), str(target_path))
        except Exception:
            if temp_path.exists():
                try:
                    temp_path.unlink()
                except OSError:
                    pass
            raise

    def apply_session(self, state: ReviewSessionState) -> ApplyReport:
        report = ApplyReport(workspace_root=self.workspace_root, dry_run=self.dry_run)
        backups: dict[Path, bytes | None] = {}

        for item in state.items:
            if item.kind == ArtifactKind.MEDIA:
                report.results.append(
                    ApplyItemResult(
                        artifact_id=item.artifact_id,
                        relative_path=item.relative_path,
                        outcome=ApplyOutcomeStatus.SKIPPED_MEDIA,
                        message="Media assets are inspected externally and skipped by text applier.",
                    )
                )
                continue

            if item.status != ReviewStatus.APPROVED:
                report.results.append(
                    ApplyItemResult(
                        artifact_id=item.artifact_id,
                        relative_path=item.relative_path,
                        outcome=ApplyOutcomeStatus.SKIPPED_UNAPPROVED,
                        message=f"Skipped because status is {item.status.value!r} (requires 'approved').",
                    )
                )
                continue

            if item.comments and not self.allow_commented:
                report.results.append(
                    ApplyItemResult(
                        artifact_id=item.artifact_id,
                        relative_path=item.relative_path,
                        outcome=ApplyOutcomeStatus.SKIPPED_HAS_COMMENTS,
                        message=f"Skipped because {len(item.comments)} line comment(s) remain attached.",
                    )
                )
                continue

            try:
                safe_path = resolve_safe_workspace_path(self.workspace_root, item.relative_path)
            except PathSecurityError as exc:
                report.results.append(
                    ApplyItemResult(
                        artifact_id=item.artifact_id,
                        relative_path=item.relative_path,
                        outcome=ApplyOutcomeStatus.FAILED_SECURITY,
                        message=str(exc),
                    )
                )
                continue

            try:
                final_content = self._compute_target_content(item, safe_path)
            except DiffParseError as exc:
                report.results.append(
                    ApplyItemResult(
                        artifact_id=item.artifact_id,
                        relative_path=item.relative_path,
                        outcome=ApplyOutcomeStatus.FAILED_DIFF,
                        message=f"Diff application failed: {exc}",
                        resolved_target=safe_path,
                    )
                )
                continue
            except OSError as exc:
                report.results.append(
                    ApplyItemResult(
                        artifact_id=item.artifact_id,
                        relative_path=item.relative_path,
                        outcome=ApplyOutcomeStatus.FAILED_IO,
                        message=f"Failed reading base file: {exc}",
                        resolved_target=safe_path,
                    )
                )
                continue

            if self.dry_run:
                report.results.append(
                    ApplyItemResult(
                        artifact_id=item.artifact_id,
                        relative_path=item.relative_path,
                        outcome=ApplyOutcomeStatus.APPLIED,
                        message=f"[dry-run] Would write {len(final_content.encode('utf-8'))} bytes to {safe_path}.",
                        resolved_target=safe_path,
                    )
                )
                continue

            if safe_path not in backups:
                backups[safe_path] = safe_path.read_bytes() if safe_path.exists() else None

            try:
                self._atomic_write_text(safe_path, final_content)
                report.results.append(
                    ApplyItemResult(
                        artifact_id=item.artifact_id,
                        relative_path=item.relative_path,
                        outcome=ApplyOutcomeStatus.APPLIED,
                        message=f"Wrote {len(final_content.encode('utf-8'))} bytes atomically.",
                        resolved_target=safe_path,
                    )
                )
            except OSError as exc:
                # Roll back any prior writes in this batch
                for prev_path, prev_bytes in backups.items():
                    try:
                        if prev_bytes is None and prev_path.exists():
                            prev_path.unlink()
                        elif prev_bytes is not None:
                            prev_path.parent.mkdir(parents=True, exist_ok=True)
                            prev_path.write_bytes(prev_bytes)
                    except OSError:
                        pass
                report.results.append(
                    ApplyItemResult(
                        artifact_id=item.artifact_id,
                        relative_path=item.relative_path,
                        outcome=ApplyOutcomeStatus.FAILED_IO,
                        message=f"Write failed and batch rolled back: {exc}",
                        resolved_target=safe_path,
                    )
                )
                break

        return report

```

---

## CLI Integration & Unit Tests

### Updating `src/ez_finisher/cli.py`

Add `--apply`, `--dry-run`, and `--allow-commented` flags so `ez-finisher` can apply approved, comment-free artifacts immediately after exiting the interactive review loop or from a non-interactive run.

```python
from __future__ import annotations

import argparse
from pathlib import Path

from .applier import SafeFilesystemApplier
from .models import ArtifactItem, ArtifactKind, ReviewSessionState
from .state import ArtifactReviewController
from .ui.app_loop import InteractiveReviewApp
from .ui.picker_overlay import render_picker_header
from .watcher import load_workspace_artifacts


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
parser = argparse.ArgumentParser(prog="ez-finisher", description="Interactive artifact review & applier")
parser.add_argument("--workspace", type=Path, default=Path("."), help="Target repository workspace path")
parser.add_argument("--staged", type=Path, default=None, help="Optional directory containing staged agent artifacts")
parser.add_argument("--export", type=Path, default=None, help="Optional path to write JSON review decisions")
parser.add_argument("--apply", action="store_true", help="Apply approved, comment-free edits to workspace")
parser.add_argument("--dry-run", action="store_true", help="Simulate applying edits without modifying files")
parser.add_argument(
"--allow-commented",
action="store_true",
help="Allow applying approved artifacts even if line comments remain",
)
parser.add_argument("--non-interactive", action="store_true", help="Print picker summary without starting TUI")
args = parser.parse_args()

```
resolved_workspace = args.workspace.resolve()
state = (
    load_workspace_artifacts(resolved_workspace, staged_dir=args.staged)
    if args.staged is not None
    else build_default_session(resolved_workspace)
)
controller = ArtifactReviewController(state)

if args.non_interactive:
    print(render_picker_header(state))
    for item in state.actionable_items():
        print(f"  [{item.status.value}] {item.relative_path}")
else:
    tui = InteractiveReviewApp(state=state)
    state = tui.run()
    controller = ArtifactReviewController(state)

if args.export:
    controller.export_payload(args.export)
    print(f"Exported review state to {args.export}")

if args.apply or args.dry_run:
    applier = SafeFilesystemApplier(
        workspace_root=resolved_workspace,
        allow_commented=args.allow_commented,
        dry_run=args.dry_run,
    )
    report = applier.apply_session(state)
    print(
        f"Apply summary: applied={report.applied_count}, skipped={report.skipped_count}, failed={report.failed_count}"
    )
    for res in report.results:
        print(f"  [{res.outcome.value}] {res.relative_path}: {res.message}")

```

if **name** == "**main**":
main()

```

### Parser & Applier Tests (`tests/test_applier.py`)

```python
from pathlib import Path

from ez_finisher.applier import ApplyOutcomeStatus, SafeFilesystemApplier
from ez_finisher.diff_parser import apply_parsed_diff_to_text, parse_unified_diff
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


def test_applier_gates_unapproved_commented_and_traversal(tmp_path: Path) -> None:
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
            ArtifactItem(
                artifact_id="esc-1",
                relative_path="../../outside_escape.py",
                kind=ArtifactKind.CODE,
                status=ReviewStatus.APPROVED,
                is_new_file=True,
                content="BAD = True\n",
            ),
        ],
    )

    applier = SafeFilesystemApplier(workspace_root=tmp_path)
    report = applier.apply_session(state)

    by_id = {r.artifact_id: r for r in report.results}
    assert by_id["ok-1"].outcome == ApplyOutcomeStatus.APPLIED
    assert (tmp_path / "pkg" / "ready.py").read_text(encoding="utf-8") == "VALUE = 42\n"

    assert by_id["cmt-1"].outcome == ApplyOutcomeStatus.SKIPPED_HAS_COMMENTS
    assert not (tmp_path / "pkg" / "commented.py").exists()

    assert by_id["rej-1"].outcome == ApplyOutcomeStatus.SKIPPED_UNAPPROVED
    assert not (tmp_path / "pkg" / "rejected.py").exists()

    assert by_id["esc-1"].outcome == ApplyOutcomeStatus.FAILED_SECURITY
    assert not (tmp_path.parent / "outside_escape.py").exists()

```