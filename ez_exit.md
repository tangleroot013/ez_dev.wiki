## Thread Submission Payload Formatter (`src/ez_finisher/submission_payload.py`)

When a human reviewer presses `Esc` in the **Artifact Picker** overlay (`UIMode.PICKER`), `ez_finisher` exits the selection checklist and dispatches the review outcome back to the agent thread. Rather than sending an unformatted list of file paths or raw internal models, a dedicated **thread submission payload formatter** packages the complete review snapshot into a structured, versioned event envelope (`ThreadSubmissionPayload`) containing:

1. **Event Metadata & Session Context**: `event_type` (`"artifact_review_submitted"`), `schema_version`, `session_id`, `workspace_root`, and a UTC ISO-8601 `submitted_at` timestamp so downstream agent loops can correlate checkpoints across long-running engineering tasks.
2. **Aggregate Review Telemetry (`SubmissionSummary`)**: Exact counts of `total_items`, `actionable_items`, `media_items`, `approved_count`, `rejected_count`, `pending_count`, `comment_hold_count` (artifacts marked `approved` that still carry line-level comments), and `total_comments`.
3. **Categorized & Per-Artifact Decision Records (`ArtifactDecisionRecord`)**: Every actionable artifact is serialized with its `artifact_id`, `relative_path`, `kind`, `status`, `is_new_file`, `has_comments`, `requires_apply`, `requires_revision`, ordered `comments` (`line_number`, `author`, `body`), and an optional `proposed_diff` snippet so the coding agent has full visibility into what passed, what was rejected, and what line-level guidance was left.
4. **Thread Summary Block (`thread_message`)**: A concise, human- and agent-readable Markdown summary suitable for injecting directly into an agent conversation turn alongside structured JSON fields (`to_json()` / `to_dict()`).

### Implementation (`src/ez_finisher/submission_payload.py`)

```python
from __future__ import annotations

import json
from dataclasses import dataclass, field
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

from .models import ArtifactItem, ArtifactKind, LineComment, ReviewSessionState, ReviewStatus


SUBMISSION_EVENT_TYPE = "artifact_review_submitted"
SUBMISSION_SCHEMA_VERSION = 1


@dataclass(frozen=True)
class SerializedLineComment:
    """Normalized line-level review note attached to an artifact."""

    line_number: int
    author: str
    body: str

    def to_dict(self) -> dict[str, Any]:
        return {
            "line_number": self.line_number,
            "author": self.author,
            "body": self.body,
        }


@dataclass(frozen=True)
class ArtifactDecisionRecord:
    """Structured review decision and comment payload for a single artifact."""

    artifact_id: str
    relative_path: str
    kind: ArtifactKind
    status: ReviewStatus
    is_new_file: bool
    comments: list[SerializedLineComment] = field(default_factory=list)
    proposed_diff: str = ""

    @property
    def has_comments(self) -> bool:
        return len(self.comments) > 0

    @property
    def requires_apply(self) -> bool:
        return (
            self.kind != ArtifactKind.MEDIA
            and self.status == ReviewStatus.APPROVED
            and not self.has_comments
        )

    @property
    def requires_revision(self) -> bool:
        return self.kind != ArtifactKind.MEDIA and (
            self.status == ReviewStatus.REJECTED or self.has_comments
        )

    def to_dict(self, include_diff: bool = False) -> dict[str, Any]:
        data: dict[str, Any] = {
            "artifact_id": self.artifact_id,
            "relative_path": self.relative_path,
            "kind": self.kind.value,
            "status": self.status.value,
            "is_new_file": self.is_new_file,
            "has_comments": self.has_comments,
            "requires_apply": self.requires_apply,
            "requires_revision": self.requires_revision,
            "comments": [c.to_dict() for c in self.comments],
        }
        if include_diff and self.proposed_diff:
            data["proposed_diff"] = self.proposed_diff
        return data


@dataclass(frozen=True)
class SubmissionSummary:
    """Aggregate counts across all artifacts in a submitted review session."""

    total_items: int
    actionable_items: int
    media_items: int
    approved_count: int
    rejected_count: int
    pending_count: int
    comment_hold_count: int
    total_comments: int

    def to_dict(self) -> dict[str, int]:
        return {
            "total_items": self.total_items,
            "actionable_items": self.actionable_items,
            "media_items": self.media_items,
            "approved_count": self.approved_count,
            "rejected_count": self.rejected_count,
            "pending_count": self.pending_count,
            "comment_hold_count": self.comment_hold_count,
            "total_comments": self.total_comments,
        }


@dataclass(frozen=True)
class ThreadSubmissionPayload:
    """Complete structured event emitted to the agent thread when `/artifact` closes via Esc."""

    event_type: str
    schema_version: int
    session_id: str
    workspace_root: str
    submitted_at: str
    summary: SubmissionSummary
    decisions: list[ArtifactDecisionRecord]
    approved_paths: list[str]
    rejected_paths: list[str]
    pending_paths: list[str]
    commented_paths: list[str]
    media_paths: list[str]
    thread_message: str

    def to_dict(self, include_diffs: bool = False) -> dict[str, Any]:
        return {
            "event_type": self.event_type,
            "schema_version": self.schema_version,
            "session_id": self.session_id,
            "workspace_root": self.workspace_root,
            "submitted_at": self.submitted_at,
            "summary": self.summary.to_dict(),
            "approved_paths": list(self.approved_paths),
            "rejected_paths": list(self.rejected_paths),
            "pending_paths": list(self.pending_paths),
            "commented_paths": list(self.commented_paths),
            "media_paths": list(self.media_paths),
            "decisions": [d.to_dict(include_diff=include_diffs) for d in self.decisions],
            "thread_message": self.thread_message,
        }

    def to_json(self, indent: int = 2, include_diffs: bool = False) -> str:
        return json.dumps(self.to_dict(include_diffs=include_diffs), indent=indent, ensure_ascii=False)


def _normalize_comments(comments: list[LineComment]) -> list[SerializedLineComment]:
    ordered = sorted(comments, key=lambda c: (c.line_number, c.author))
    return [
        SerializedLineComment(
            line_number=c.line_number,
            author=c.author.strip() or "reviewer",
            body=c.body.strip(),
        )
        for c in ordered
        if c.body.strip()
    ]


class ThreadSubmissionFormatter:
    """Builds a structured agent thread event from a `ReviewSessionState` upon `Esc` submission."""

    def __init__(self, include_diffs: bool = False) -> None:
        self.include_diffs = include_diffs

    def format_payload(
        self,
        state: ReviewSessionState,
        submitted_at: str | None = None,
    ) -> ThreadSubmissionPayload:
        timestamp = submitted_at or datetime.now(timezone.utc).isoformat()
        decisions: list[ArtifactDecisionRecord] = []
        approved_paths: list[str] = []
        rejected_paths: list[str] = []
        pending_paths: list[str] = []
        commented_paths: list[str] = []
        media_paths: list[str] = []

        comment_hold_count = 0
        total_comments = 0

        for item in state.items:
            if item.kind == ArtifactKind.MEDIA:
                media_paths.append(item.relative_path)
                continue

            normalized_comments = _normalize_comments(item.comments)
            total_comments += len(normalized_comments)

            record = ArtifactDecisionRecord(
                artifact_id=item.artifact_id,
                relative_path=item.relative_path,
                kind=item.kind,
                status=item.status,
                is_new_file=item.is_new_file,
                comments=normalized_comments,
                proposed_diff=item.proposed_diff if self.include_diffs else "",
            )
            decisions.append(record)

            if item.status == ReviewStatus.APPROVED:
                approved_paths.append(item.relative_path)
                if normalized_comments:
                    comment_hold_count += 1
            elif item.status == ReviewStatus.REJECTED:
                rejected_paths.append(item.relative_path)
            else:
                pending_paths.append(item.relative_path)

            if normalized_comments:
                commented_paths.append(item.relative_path)

        actionable_count = len(decisions)
        summary = SubmissionSummary(
            total_items=len(state.items),
            actionable_items=actionable_count,
            media_items=len(media_paths),
            approved_count=len(approved_paths),
            rejected_count=len(rejected_paths),
            pending_count=len(pending_paths),
            comment_hold_count=comment_hold_count,
            total_comments=total_comments,
        )

        thread_message = self._build_thread_message(
            session_id=state.session_id,
            summary=summary,
            decisions=decisions,
            media_paths=media_paths,
        )

        return ThreadSubmissionPayload(
            event_type=SUBMISSION_EVENT_TYPE,
            schema_version=SUBMISSION_SCHEMA_VERSION,
            session_id=state.session_id,
            workspace_root=str(state.workspace_root),
            submitted_at=timestamp,
            summary=summary,
            decisions=decisions,
            approved_paths=approved_paths,
            rejected_paths=rejected_paths,
            pending_paths=pending_paths,
            commented_paths=commented_paths,
            media_paths=media_paths,
            thread_message=thread_message,
        )

    def _build_thread_message(
        self,
        session_id: str,
        summary: SubmissionSummary,
        decisions: list[ArtifactDecisionRecord],
        media_paths: list[str],
    ) -> str:
        lines: list[str] = [
            f"[artifact_review_submitted] session={session_id} | "
            f"approved={summary.approved_count} rejected={summary.rejected_count} "
            f"pending={summary.pending_count} comments={summary.total_comments}"
        ]

        for rec in decisions:
            badge = {
                ReviewStatus.APPROVED: "✓ approved",
                ReviewStatus.REJECTED: "✗ rejected",
                ReviewStatus.PENDING: "· pending",
            }[rec.status]
            hold_note = " [comment-hold]" if rec.status == ReviewStatus.APPROVED and rec.has_comments else ""
            lines.append(f"- {badge}{hold_note}: {rec.relative_path} ({rec.artifact_id})")
            for c in rec.comments:
                lines.append(f"    L{c.line_number} ({c.author}): {c.body}")

        if media_paths:
            lines.append(f"- media assets inspected ({len(media_paths)}): {', '.join(media_paths)}")

        return "\n".join(lines)

```

---

## Wiring Thread Submission into `InteractiveReviewApp` (`src/ez_finisher/ui/app_loop.py`)

When the user presses `Esc` in `UIMode.PICKER`, `_picker_escape` cleans up any active Kitty graphics, optionally writes the session snapshot (`session_snapshot_path`), formats the structured `ThreadSubmissionPayload` via `ThreadSubmissionFormatter().format_payload(self.state)`, stores it on `self.last_submission_payload`, invokes an optional `on_submit_payload: Callable[[ThreadSubmissionPayload], None] | None` callback in addition to `on_submit(self.state)`, and exits the `prompt_toolkit` application cleanly:

```python
# Inside InteractiveReviewApp fields:
last_submission_payload: ThreadSubmissionPayload | None = None
on_submit_payload: Callable[[ThreadSubmissionPayload], None] | None = None

# Inside _picker_escape(event):
def _picker_escape(event) -> None:
    self._emit_kitty_cleanup(event=event)
    if self.session_snapshot_path is not None:
        save_session_state(self.state, snapshot_path=self.session_snapshot_path)
    payload = ThreadSubmissionFormatter().format_payload(self.state)
    self.last_submission_payload = payload
    if self.on_submit_payload:
        self.on_submit_payload(payload)
    if self.on_submit:
        self.on_submit(self.state)
    app.exit(result=self.state)

```

---

## Unit Tests for Thread Submission Payload (`tests/test_submission_payload.py`)

```python
import json
from pathlib import Path

from ez_finisher.cli import build_default_session
from ez_finisher.models import ReviewStatus
from ez_finisher.state import ArtifactReviewController
from ez_finisher.submission_payload import (
    SUBMISSION_EVENT_TYPE,
    SUBMISSION_SCHEMA_VERSION,
    ThreadSubmissionFormatter,
)


def test_thread_submission_payload_packages_approvals_rejections_and_comments(tmp_path: Path) -> None:
    state = build_default_session(tmp_path)
    controller = ArtifactReviewController(state)

    controller.set_status("art-01", ReviewStatus.APPROVED)
    controller.set_status("art-02", ReviewStatus.APPROVED)
    controller.upsert_comment("art-02", 4, "Clarify queue consumer concurrency limits.")
    controller.set_status("art-03", ReviewStatus.REJECTED)
    controller.upsert_comment("art-03", 3, "Add backpressure handling for high-rate bursts.")

    formatter = ThreadSubmissionFormatter(include_diffs=False)
    payload = formatter.format_payload(state, submitted_at="2026-12-14T20:05:00+00:00")

    assert payload.event_type == SUBMISSION_EVENT_TYPE
    assert payload.schema_version == SUBMISSION_SCHEMA_VERSION
    assert payload.session_id == state.session_id
    assert payload.submitted_at == "2026-12-14T20:05:00+00:00"

    assert payload.summary.total_items == 4
    assert payload.summary.actionable_items == 3
    assert payload.summary.media_items == 1
    assert payload.summary.approved_count == 2
    assert payload.summary.rejected_count == 1
    assert payload.summary.pending_count == 0
    assert payload.summary.comment_hold_count == 1
    assert payload.summary.total_comments == 2

    assert payload.approved_paths == ["release_notes.md", "implementation_plan.md"]
    assert payload.rejected_paths == ["data_processor.py"]
    assert payload.media_paths == ["assets/architecture_topology.png"]

    by_id = {d.artifact_id: d for d in payload.decisions}
    assert by_id["art-01"].requires_apply is True
    assert by_id["art-01"].requires_revision is False
    assert by_id["art-02"].requires_apply is False
    assert by_id["art-02"].requires_revision is True
    assert by_id["art-03"].requires_apply is False
    assert by_id["art-03"].requires_revision is True
    assert by_id["art-03"].comments[0].line_number == 3

    parsed = json.loads(payload.to_json())
    assert parsed["event_type"] == "artifact_review_submitted"
    assert len(parsed["decisions"]) == 3
    assert "L3 (reviewer): Add backpressure handling for high-rate bursts." in payload.thread_message

```

## Thread Submission Payload Formatter (`src/ez_finisher/thread_submission.py`)

When pressing `Esc` in the `/artifact` picker, `ez_finisher` can package the review session's approved files, rejected files, pending items, and line-level comments into a structured thread submission event (`ThreadSubmissionEvent`) ready for an agent runtime, CLI JSON/Markdown consumer, or callback hook.

### Payload Structure

1. **Event Metadata**: Includes `event_type` (`"artifact_review_submitted"`), `session_id`, `workspace_root`, and a UTC ISO-8601 `submitted_at` timestamp.
2. **Categorized Artifact Decisions**: Groups actionable artifacts into `approved`, `rejected`, and `pending` entries, preserving `artifact_id`, `relative_path`, `kind`, `is_new_file`, and sorted `comments` (`line_number`, `author`, `body`).
3. **Summary Counts**: Provides quick counts (`approved_count`, `rejected_count`, `pending_count`, `total_comments`) and an optional synthesized revision prompt when rejected files or line comments exist.

### Implementation (`src/ez_finisher/thread_submission.py`)

```python
from __future__ import annotations

import json
from dataclasses import dataclass, field
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

from .feedback_synthesizer import FeedbackSynthesizer
from .models import ArtifactItem, ReviewSessionState, ReviewStatus


@dataclass(frozen=True)
class ArtifactDecisionPayload:
    """Serialized review decision for a single artifact in a thread submission."""

    artifact_id: str
    relative_path: str
    kind: str
    status: str
    is_new_file: bool
    comments: list[dict[str, Any]] = field(default_factory=list)


@dataclass(frozen=True)
class ThreadSubmissionEvent:
    """Structured event emitted when pressing Esc in the /artifact picker."""

    event_type: str
    session_id: str
    workspace_root: str
    submitted_at: str
    approved: list[ArtifactDecisionPayload] = field(default_factory=list)
    rejected: list[ArtifactDecisionPayload] = field(default_factory=list)
    pending: list[ArtifactDecisionPayload] = field(default_factory=list)
    revision_prompt: str = ""

    @property
    def approved_count(self) -> int:
        return len(self.approved)

    @property
    def rejected_count(self) -> int:
        return len(self.rejected)

    @property
    def pending_count(self) -> int:
        return len(self.pending)

    @property
    def total_comments(self) -> int:
        all_items = [*self.approved, *self.rejected, *self.pending]
        return sum(len(item.comments) for item in all_items)

    def to_dict(self) -> dict[str, Any]:
        return {
            "event_type": self.event_type,
            "session_id": self.session_id,
            "workspace_root": self.workspace_root,
            "submitted_at": self.submitted_at,
            "summary": {
                "approved_count": self.approved_count,
                "rejected_count": self.rejected_count,
                "pending_count": self.pending_count,
                "total_comments": self.total_comments,
            },
            "approved": [item.__dict__ for item in self.approved],
            "rejected": [item.__dict__ for item in self.rejected],
            "pending": [item.__dict__ for item in self.pending],
            "revision_prompt": self.revision_prompt,
        }

    def to_json(self, indent: int = 2) -> str:
        return json.dumps(self.to_dict(), indent=indent, ensure_ascii=False)


def _to_decision_payload(item: ArtifactItem) -> ArtifactDecisionPayload:
    sorted_comments = sorted(item.comments, key=lambda c: (c.line_number, c.author))
    return ArtifactDecisionPayload(
        artifact_id=item.artifact_id,
        relative_path=item.relative_path,
        kind=item.kind.value,
        status=item.status.value,
        is_new_file=item.is_new_file,
        comments=[c.model_dump() for c in sorted_comments],
    )


def build_thread_submission_event(
    state: ReviewSessionState,
    submitted_at: str | None = None,
    include_revision_prompt: bool = True,
) -> ThreadSubmissionEvent:
    """Package approved edits, rejections, and line comments into a structured submission event."""
    timestamp = submitted_at or datetime.now(timezone.utc).isoformat()
    approved: list[ArtifactDecisionPayload] = []
    rejected: list[ArtifactDecisionPayload] = []
    pending: list[ArtifactDecisionPayload] = []

    for item in state.items:
        if not item.is_actionable:
            continue
        payload = _to_decision_payload(item)
        if item.status == ReviewStatus.APPROVED:
            approved.append(payload)
        elif item.status == ReviewStatus.REJECTED:
            rejected.append(payload)
        else:
            pending.append(payload)

    revision_prompt = ""
    if include_revision_prompt and (rejected or any(p.comments for p in approved + pending)):
        revision_prompt = FeedbackSynthesizer().synthesize(state).markdown_prompt

    return ThreadSubmissionEvent(
        event_type="artifact_review_submitted",
        session_id=state.session_id,
        workspace_root=str(state.workspace_root),
        submitted_at=timestamp,
        approved=approved,
        rejected=rejected,
        pending=pending,
        revision_prompt=revision_prompt,
    )


def write_thread_submission_event(
    state: ReviewSessionState,
    output_path: Path,
    submitted_at: str | None = None,
) -> ThreadSubmissionEvent:
    """Build and write the serialized thread submission JSON event to `output_path`."""
    event = build_thread_submission_event(state=state, submitted_at=submitted_at)
    output_path.parent.mkdir(parents=True, exist_ok=True)
    output_path.write_text(event.to_json() + "\n", encoding="utf-8")
    return event

```

---

## Wiring Submission into `InteractiveReviewApp` (`src/ez_finisher/ui/app_loop.py`)

When pressing the configured `close_and_submit` key (`escape`) in picker mode, `InteractiveReviewApp` can build the `ThreadSubmissionEvent`, store it on `last_submission_event`, and invoke an optional `on_submission_event: Callable[[ThreadSubmissionEvent], None] | None` callback alongside `on_submit`:

```python
# Inside InteractiveReviewApp:
last_submission_event: ThreadSubmissionEvent | None = None
on_submission_event: Callable[[ThreadSubmissionEvent], None] | None = None

# Inside _picker_escape(event):
self._emit_kitty_cleanup(event=event)
if self.session_snapshot_path is not None:
    save_session_state(self.state, snapshot_path=self.session_snapshot_path)
submission = build_thread_submission_event(self.state)
self.last_submission_event = submission
if self.on_submission_event:
    self.on_submission_event(submission)
if self.on_submit:
    self.on_submit(self.state)
app.exit(result=self.state)

```

---

## Unit Test (`tests/test_thread_submission.py`)

```python
import json
from pathlib import Path

from ez_finisher.models import ArtifactItem, ArtifactKind, LineComment, ReviewSessionState, ReviewStatus
from ez_finisher.thread_submission import build_thread_submission_event, write_thread_submission_event


def test_thread_submission_event_packages_decisions_and_comments(tmp_path: Path) -> None:
    state = ReviewSessionState(
        session_id="session-submit-01",
        workspace_root=tmp_path,
        items=[
            ArtifactItem(
                artifact_id="art-1",
                relative_path="release_notes.md",
                kind=ArtifactKind.PLAN_MARKDOWN,
                status=ReviewStatus.APPROVED,
                is_new_file=True,
                content="# v2.0.0\n",
            ),
            ArtifactItem(
                artifact_id="art-2",
                relative_path="data_processor.py",
                kind=ArtifactKind.CODE,
                status=ReviewStatus.REJECTED,
                content="def process():\n    pass\n",
                comments=[LineComment(line_number=2, body="Implement batch queue ingestion.")],
            ),
            ArtifactItem(
                artifact_id="art-3",
                relative_path="utils.py",
                kind=ArtifactKind.CODE,
                status=ReviewStatus.PENDING,
                content="X = 1\n",
            ),
        ],
    )

    event = build_thread_submission_event(state, submitted_at="2026-12-14T20:04:00+00:00")
    assert event.event_type == "artifact_review_submitted"
    assert event.approved_count == 1
    assert event.rejected_count == 1
    assert event.pending_count == 1
    assert event.total_comments == 1
    assert "Implement batch queue ingestion." in event.revision_prompt

    out_file = tmp_path / "submission_event.json"
    write_thread_submission_event(state, out_file, submitted_at="2026-12-14T20:04:00+00:00")
    loaded = json.loads(out_file.read_text(encoding="utf-8"))
    assert loaded["summary"]["rejected_count"] == 1
    assert loaded["rejected"][0]["relative_path"] == "data_processor.py"

```