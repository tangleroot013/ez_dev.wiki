## Session Persistence & Resume Helpers (`src/ez_finisher/session_store.py`)

Persisting and resuming an `/artifact` review session across terminal sessions allows you to pause mid-audit, close your shell or detach from a terminal multiplexer, and re-enter the exact same checklist state, review statuses (`pending`, `approved`, `rejected`), line-level comments (`💬`), Mermaid rendering mode (`ascii`, `kitty`, `raw`), zoom level (`ctrl+=` / `ctrl+-`), line gutter toggle (`l`), and collapsible **Media** drawer expansion state without losing work.

### Key Capabilities of Session Persistence

1. **Atomic JSON Snapshot Serialization (`save_session_state`)**: Writes a versioned JSON envelope containing `schema_version`, `saved_at` timestamp, `workspace_root`, and the full `ReviewSessionState` payload to disk using a temporary file and `os.replace(...)` so interrupted writes never corrupt an existing saved session.
2. **Safe Session Restoration (`load_session_state`)**: Reads a saved session snapshot, validates schemas through Pydantic (`ReviewSessionState.model_validate(...)`), optionally reconciles against the current `workspace_root` or newly staged artifacts while preserving prior decisions and line comments by `artifact_id` or `relative_path`, and provides clean error handling when a file is missing or malformed.
3. **Session Listing & Latest-Session Lookup (`list_saved_sessions`, `load_latest_session`)**: Indexes saved session files under a configurable state directory (such as `.ez_finisher/sessions` or `~/.local/state/ez_finisher/sessions`) so users or scripts can resume the most recent review checkpoint directly.

---

## Implementation (`src/ez_finisher/session_store.py`)

```python
from __future__ import annotations

import json
import os
import tempfile
from dataclasses import dataclass
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

from pydantic import ValidationError

from .models import ArtifactItem, ReviewSessionState


SESSION_SCHEMA_VERSION = 1


class SessionStoreError(ValueError):
    """Raised when a session snapshot cannot be read, validated, or written safely."""


@dataclass(frozen=True)
class SavedSessionSummary:
    """Metadata describing a persisted review session file on disk."""

    path: Path
    session_id: str
    workspace_root: str
    saved_at: str
    total_artifacts: int
    pending_actionable: int


def default_session_store_dir(workspace_root: Path) -> Path:
    """Return the default per-workspace directory for persisted review sessions."""
    return workspace_root.resolve() / ".ez_finisher" / "sessions"


def build_session_snapshot_path(store_dir: Path, session_id: str) -> Path:
    """Build a filesystem-safe JSON snapshot path for `session_id` inside `store_dir`."""
    safe_name = "".join(
        ch if ch.isalnum() or ch in {"-", "_", "."} else "_"
        for ch in session_id.strip()
    ) or "default-session"
    return store_dir.resolve() / f"{safe_name}.json"


def serialize_session_envelope(state: ReviewSessionState, saved_at: str | None = None) -> dict[str, Any]:
    """Serialize a `ReviewSessionState` into a versioned JSON-compatible envelope."""
    timestamp = saved_at or datetime.now(timezone.utc).isoformat()
    state_dict = state.model_dump(mode="json")
    return {
        "schema_version": SESSION_SCHEMA_VERSION,
        "saved_at": timestamp,
        "session": state_dict,
    }


def deserialize_session_envelope(raw_payload: dict[str, Any]) -> tuple[ReviewSessionState, str]:
    """Validate and deserialize a session snapshot envelope into `ReviewSessionState`."""
    if not isinstance(raw_payload, dict):
        raise SessionStoreError("Session snapshot root must be a JSON object.")

    version = raw_payload.get("schema_version", SESSION_SCHEMA_VERSION)
    if version != SESSION_SCHEMA_VERSION:
        raise SessionStoreError(f"Unsupported session schema_version: {version!r}")

    session_data = raw_payload.get("session")
    if not isinstance(session_data, dict):
        raise SessionStoreError("Session snapshot is missing a valid 'session' object.")

    try:
        state = ReviewSessionState.model_validate(session_data)
    except ValidationError as exc:
        raise SessionStoreError(f"Invalid session state schema: {exc}") from exc

    saved_at = str(raw_payload.get("saved_at") or "")
    return state, saved_at


def save_session_state(
    state: ReviewSessionState,
    snapshot_path: Path | None = None,
    store_dir: Path | None = None,
) -> Path:
    """Atomically write `state` to disk and return the resulting snapshot file path."""
    target_dir = (store_dir or default_session_store_dir(state.workspace_root)).resolve()
    target_path = (snapshot_path or build_session_snapshot_path(target_dir, state.session_id)).resolve()
    target_path.parent.mkdir(parents=True, exist_ok=True)

    envelope = serialize_session_envelope(state)
    serialized = json.dumps(envelope, indent=2, ensure_ascii=False) + "\n"

    fd, temp_name = tempfile.mkstemp(
        prefix=".ez_session_tmp_",
        suffix=".json",
        dir=str(target_path.parent),
    )
    temp_path = Path(temp_name)
    try:
        with os.fdopen(fd, "w", encoding="utf-8", newline="") as handle:
            handle.write(serialized)
            handle.flush()
            os.fsync(handle.fileno())
        os.replace(str(temp_path), str(target_path))
    except Exception as exc:
        if temp_path.exists():
            try:
                temp_path.unlink()
            except OSError:
                pass
        raise SessionStoreError(f"Failed to persist session snapshot to {target_path}: {exc}") from exc

    return target_path


def load_session_state(snapshot_path: Path) -> ReviewSessionState:
    """Load and validate a persisted `ReviewSessionState` from `snapshot_path`."""
    resolved = snapshot_path.resolve()
    if not resolved.exists() or not resolved.is_file():
        raise SessionStoreError(f"Session snapshot file does not exist: {resolved}")

    try:
        raw_text = resolved.read_text(encoding="utf-8")
        raw_payload = json.loads(raw_text)
    except (OSError, json.JSONDecodeError) as exc:
        raise SessionStoreError(f"Unable to parse session snapshot {resolved}: {exc}") from exc

    state, _ = deserialize_session_envelope(raw_payload)
    return state


def merge_resumed_decisions(
    current_state: ReviewSessionState,
    saved_state: ReviewSessionState,
) -> ReviewSessionState:
    """Merge prior review statuses, line comments, and viewer preferences onto `current_state`."""
    by_id: dict[str, ArtifactItem] = {item.artifact_id: item for item in saved_state.items}
    by_path: dict[str, ArtifactItem] = {item.relative_path: item for item in saved_state.items}

    merged_items: list[ArtifactItem] = []
    for item in current_state.items:
        prior = by_id.get(item.artifact_id) or by_path.get(item.relative_path)
        if prior is not None:
            merged_items.append(
                item.model_copy(
                    update={
                        "status": prior.status,
                        "comments": [c.model_copy(deep=True) for c in prior.comments],
                    }
                )
            )
        else:
            merged_items.append(item.model_copy(deep=True))

    return current_state.model_copy(
        update={
            "session_id": saved_state.session_id,
            "items": merged_items,
            "media_drawer_expanded": saved_state.media_drawer_expanded,
            "mermaid_mode": saved_state.mermaid_mode,
            "zoom_percent": saved_state.zoom_percent,
            "show_line_gutter": saved_state.show_line_gutter,
        }
    )


def list_saved_sessions(store_dir: Path) -> list[SavedSessionSummary]:
    """List valid persisted session snapshots in `store_dir`, sorted newest-first."""
    resolved_dir = store_dir.resolve()
    if not resolved_dir.exists() or not resolved_dir.is_dir():
        return []

    summaries: list[SavedSessionSummary] = []
    for candidate in sorted(resolved_dir.glob("*.json")):
        try:
            raw_payload = json.loads(candidate.read_text(encoding="utf-8"))
            state, saved_at = deserialize_session_envelope(raw_payload)
        except (OSError, json.JSONDecodeError, SessionStoreError):
            continue

        summaries.append(
            SavedSessionSummary(
                path=candidate,
                session_id=state.session_id,
                workspace_root=str(state.workspace_root),
                saved_at=saved_at,
                total_artifacts=len(state.items),
                pending_actionable=state.pending_actionable_count,
            )
        )

    summaries.sort(key=lambda s: (s.saved_at, s.path.name), reverse=True)
    return summaries


def load_latest_session(store_dir: Path) -> ReviewSessionState | None:
    """Load the most recently saved session snapshot from `store_dir`, or `None` if empty."""
    sessions = list_saved_sessions(store_dir)
    if not sessions:
        return None
    return load_session_state(sessions[0].path)

```

---

## Wiring Session Save & Resume into `cli.py` and `InteractiveReviewApp`

### CLI Flags (`--save-session`, `--resume-session`, `--resume-latest`)

Adding `--save-session`, `--resume-session <path>`, and `--resume-latest` to `src/ez_finisher/cli.py` enables saving review progress on exit and seamlessly restoring paused `/artifact` reviews in a new terminal session:

```python
# Inside src/ez_finisher/cli.py argument parser:
parser.add_argument(
    "--save-session",
    type=Path,
    default=None,
    help="Optional path to save full session state snapshot for later resumption",
)
parser.add_argument(
    "--resume-session",
    type=Path,
    default=None,
    help="Path to a previously saved session JSON snapshot to resume",
)
parser.add_argument(
    "--resume-latest",
    action="store_true",
    help="Resume the most recent saved session snapshot from the workspace session store",
)

# Resolving initial session state before launching TUI or non-interactive output:
store_dir = default_session_store_dir(resolved_workspace)
if args.resume_session is not None:
    resumed = load_session_state(args.resume_session)
    state = merge_resumed_decisions(state, resumed) if args.staged is not None else resumed
elif args.resume_latest:
    latest = load_latest_session(store_dir)
    if latest is not None:
        state = merge_resumed_decisions(state, latest) if args.staged is not None else latest

# Persisting session snapshot on submit / completion:
if args.save_session is not None:
    saved_path = save_session_state(state, snapshot_path=args.save_session)
    print(f"Saved session state to {saved_path}")

```

### Automatic Snapshot Hook on Escape Submission (`src/ez_finisher/ui/app_loop.py`)

In `InteractiveReviewApp`, passing an `on_submit` callback (or attaching a `session_snapshot_path: Path | None = None`) ensures pressing `Esc` in picker mode saves the current `ReviewSessionState` before returning focus to the prompt box:

```python
# Inside InteractiveReviewApp:
session_snapshot_path: Path | None = None

# Inside _picker_escape(event):
if self.session_snapshot_path is not None:
    save_session_state(self.state, snapshot_path=self.session_snapshot_path)
if self.on_submit:
    self.on_submit(self.state)
app.exit(result=self.state)

```

---

## Unit Tests for Session Persistence (`tests/test_session_store.py`)

Verifies atomic round-trip serialization, resumption of review statuses, line-level comments, viewer settings (`mermaid_mode`, `zoom_percent`, `show_line_gutter`, `media_drawer_expanded`), decision merging onto refreshed workspace artifacts, and latest-session lookup.

```python
from pathlib import Path

from ez_finisher.cli import build_default_session
from ez_finisher.models import MermaidRenderMode, ReviewStatus
from ez_finisher.session_store import (
    list_saved_sessions,
    load_latest_session,
    load_session_state,
    merge_resumed_decisions,
    save_session_state,
)
from ez_finisher.state import ArtifactReviewController


def test_save_and_resume_session_state(tmp_path: Path) -> None:
    state = build_default_session(tmp_path)
    controller = ArtifactReviewController(state)

    controller.set_status("art-01", ReviewStatus.APPROVED)
    controller.set_status("art-03", ReviewStatus.REJECTED)
    controller.upsert_comment("art-03", 3, "Add explicit timeout and retry backoff.")
    controller.toggle_media_drawer()
    state.mermaid_mode = MermaidRenderMode.KITTY
    state.zoom_percent = 145
    state.show_line_gutter = False

    snapshot_file = tmp_path / "sessions" / "paused_review.json"
    written_path = save_session_state(state, snapshot_path=snapshot_file)
    assert written_path.exists()

    resumed = load_session_state(written_path)
    assert resumed.session_id == state.session_id
    assert resumed.items[0].status == ReviewStatus.APPROVED
    assert resumed.items[2].status == ReviewStatus.REJECTED
    assert len(resumed.items[2].comments) == 1
    assert resumed.items[2].comments[0].line_number == 3
    assert resumed.media_drawer_expanded is True
    assert resumed.mermaid_mode == MermaidRenderMode.KITTY
    assert resumed.zoom_percent == 145
    assert resumed.show_line_gutter is False

    latest = load_latest_session(tmp_path / "sessions")
    assert latest is not None
    assert latest.zoom_percent == 145
    assert len(list_saved_sessions(tmp_path / "sessions")) == 1


def test_merge_resumed_decisions_onto_refreshed_artifacts(tmp_path: Path) -> None:
    saved = build_default_session(tmp_path)
    ArtifactReviewController(saved).set_status("art-02", ReviewStatus.APPROVED)
    ArtifactReviewController(saved).upsert_comment("art-02", 7, "Clarify queue consumer concurrency.")

    refreshed = build_default_session(tmp_path)
    refreshed.items[1].content = refreshed.items[1].content + "\n## 3. Rollout Plan\nGradual ramp.\n"

    merged = merge_resumed_decisions(refreshed, saved)
    assert merged.items[1].status == ReviewStatus.APPROVED
    assert len(merged.items[1].comments) == 1
    assert "Gradual ramp." in merged.items[1].content

```

## Session Persistence & Resume Architecture

To let reviewers pause an `/artifact` session mid-audit and resume across terminal sessions without losing approvals, rejections, line-level comments, or UI preferences (`mermaid_mode`, `zoom_percent`, `show_line_gutter`, `media_drawer_expanded`), `ez_finisher` serializes and restores `ReviewSessionState` using atomic file writes and Pydantic validation.

Key safeguards in the save/load helpers:

1. **Schema-Validated Restore**: Rehydrates `ReviewSessionState` through Pydantic (`model_validate_json`), preserving `ReviewStatus`, `ArtifactKind`, `MermaidRenderMode`, and `LineComment` entries cleanly.
2. **Atomic Persistence**: Writes session snapshots to a temporary file in the target directory and swaps with `os.replace(...)` so interrupted writes never corrupt an existing checkpoint.
3. **Graceful Missing-File Handling**: Raises clear, descriptive errors (`FileNotFoundError` or `SessionPersistenceError`) when loading a missing or malformed snapshot file.

---

## Save & Load Session State Helpers (`src/ez_finisher/state.py`)

Adds `save_session_state(...)` and `load_session_state(...)` alongside `ArtifactReviewController`, allowing any checkpoint file (such as `.ez_finisher/session_state.json`) to be written on pause/exit and reloaded in a later terminal session.

```python
from __future__ import annotations

import json
import os
import tempfile
from pathlib import Path

from pydantic import ValidationError

from .models import (
    ArtifactItem,
    LineComment,
    MermaidRenderMode,
    ReviewSessionState,
    ReviewStatus,
)


class SessionPersistenceError(ValueError):
    """Raised when a saved review session file cannot be parsed or validated."""


def save_session_state(state: ReviewSessionState, state_path: Path) -> Path:
    """Atomically serialize a `ReviewSessionState` snapshot to `state_path`."""
    resolved_target = state_path.resolve()
    resolved_target.parent.mkdir(parents=True, exist_ok=True)

    payload = json.loads(state.model_dump_json())
    payload["workspace_root"] = str(Path(state.workspace_root).resolve())
    serialized = json.dumps(payload, indent=2)

    fd, tmp_name = tempfile.mkstemp(
        prefix=".ez_finisher_state_",
        suffix=".tmp",
        dir=str(resolved_target.parent),
    )
    tmp_path = Path(tmp_name)
    try:
        with os.fdopen(fd, "w", encoding="utf-8", newline="") as handle:
            handle.write(serialized)
            handle.flush()
            os.fsync(handle.fileno())
        os.replace(str(tmp_path), str(resolved_target))
    except Exception:
        if tmp_path.exists():
            try:
                tmp_path.unlink()
            except OSError:
                pass
        raise

    return resolved_target


def load_session_state(
    state_path: Path,
    workspace_override: Path | None = None,
) -> ReviewSessionState:
    """Load and validate a previously saved `ReviewSessionState` snapshot from disk."""
    resolved_path = state_path.resolve()
    if not resolved_path.exists() or not resolved_path.is_file():
        raise FileNotFoundError(f"Saved session state file not found: {resolved_path}")

    raw_text = resolved_path.read_text(encoding="utf-8")
    try:
        data = json.loads(raw_text)
    except json.JSONDecodeError as exc:
        raise SessionPersistenceError(f"Invalid JSON in session state {resolved_path}: {exc}") from exc

    if not isinstance(data, dict):
        raise SessionPersistenceError(f"Session state root must be a JSON object in {resolved_path}")

    if workspace_override is not None:
        data["workspace_root"] = str(workspace_override.resolve())

    try:
        return ReviewSessionState.model_validate(data)
    except ValidationError as exc:
        raise SessionPersistenceError(f"Schema validation failed for {resolved_path}: {exc}") from exc


class ArtifactReviewController:
    def __init__(self, state: ReviewSessionState) -> None:
        self.state = state

    def save(self, state_path: Path) -> Path:
        return save_session_state(self.state, state_path)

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

## Wiring `--state-file` / `--resume` into `src/ez_finisher/cli.py`

Pass `--state-file <path>` to persist the session state upon exiting or submitting, and `--resume` to load from that state file instead of rebuilding a fresh session:

```python
parser.add_argument(
    "--state-file",
    type=Path,
    default=None,
    help="Path to save/load paused ReviewSessionState JSON across terminal sessions",
)
parser.add_argument(
    "--resume",
    action="store_true",
    help="Resume review session from --state-file",
)

```

When `--resume` is set, call `load_session_state(args.state_file, workspace_override=resolved_workspace)`. When `args.state_file` is provided, call `save_session_state(state, args.state_file)` after the interactive review loop or non-interactive step finishes.

---

## Persistence & Resume Tests (`tests/test_session_persistence.py`)

```python
from pathlib import Path

from ez_finisher.cli import build_default_session
from ez_finisher.models import MermaidRenderMode, ReviewStatus
from ez_finisher.state import ArtifactReviewController, load_session_state, save_session_state


def test_save_and_resume_session_state(tmp_path: Path) -> None:
    state = build_default_session(tmp_path)
    controller = ArtifactReviewController(state)
    controller.set_status("art-01", ReviewStatus.APPROVED)
    controller.upsert_comment("art-03", 3, "Add timeout and retry jitter.")
    controller.cycle_mermaid_mode()  # ASCII -> KITTY
    controller.adjust_zoom(25)  # 100% -> 125%
    controller.toggle_media_drawer()

    checkpoint = tmp_path / ".ez_finisher" / "session.json"
    saved_path = save_session_state(state, checkpoint)
    assert saved_path.exists()

    resumed = load_session_state(checkpoint, workspace_override=tmp_path)
    assert resumed.session_id == state.session_id
    assert resumed.mermaid_mode == MermaidRenderMode.KITTY
    assert resumed.zoom_percent == 125
    assert resumed.media_drawer_expanded is True
    assert resumed.items[0].status == ReviewStatus.APPROVED
    assert len(resumed.items[2].comments) == 1
    assert resumed.items[2].comments[0].body == "Add timeout and retry jitter."

```