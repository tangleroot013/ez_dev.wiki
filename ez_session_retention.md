## Session Retention & Cleanup Utilities (`src/ez_finisher/session_store.py`)

As `/artifact` review sessions accumulate over time, keeping old or fully completed snapshots in `.ez_finisher/sessions` clutters session listings and consumes disk space. Adding retention and cleanup helpers lets you enforce a maximum snapshot count (`max_sessions`), remove snapshots older than a set age (`max_age_days`), or clean up sessions where all actionable artifacts have already been resolved (`completed_only=True`) while preserving snapshots that still have `pending` or `rejected` items or attached line comments.

### Retention Rules

1. **Completed vs. Active Sessions**: A session is considered **completed** when every actionable artifact (`kind` in `{CODE, PLAN_MARKDOWN}`) has a non-pending status (`approved` or `rejected`) and no line comments remain unresolved (`len(item.comments) == 0`).
2. **Count-Based Pruning (`max_sessions`)**: Sorts persisted session snapshots newest-first (`saved_at`, then filename) and deletes snapshots exceeding `max_sessions`. When `keep_active_sessions=True`, incomplete sessions are protected from count-based eviction first so active reviews are not accidentally dropped.
3. **Age-Based Pruning (`max_age_days`)**: Removes snapshots whose `saved_at` timestamp is older than `now - timedelta(days=max_age_days)`.
4. **Dry-Run Support (`dry_run=True`)**: Returns a structured `RetentionReport` listing candidate paths and counts without unlinking files until `dry_run=False`.

---

## Retention & Pruning Implementation (`src/ez_finisher/session_store.py`)

Add the following retention dataclasses and pruning functions to `src/ez_finisher/session_store.py`:

```python
from datetime import timedelta


@dataclass(frozen=True)
class RetentionPolicy:
    """Configuration rules for pruning persisted review session snapshots."""

    max_sessions: int | None = None
    max_age_days: int | None = None
    prune_completed_only: bool = False
    keep_active_sessions: bool = True

    def normalized(self) -> RetentionPolicy:
        safe_max_sessions = max(0, self.max_sessions) if self.max_sessions is not None else None
        safe_max_age_days = max(0, self.max_age_days) if self.max_age_days is not None else None
        return RetentionPolicy(
            max_sessions=safe_max_sessions,
            max_age_days=safe_max_age_days,
            prune_completed_only=self.prune_completed_only,
            keep_active_sessions=self.keep_active_sessions,
        )


@dataclass(frozen=True)
class RetentionReport:
    """Summary of removed and retained session snapshot files."""

    store_dir: Path
    dry_run: bool
    removed_paths: list[Path]
    retained_paths: list[Path]

    @property
    def removed_count(self) -> int:
        return len(self.removed_paths)

    @property
    def retained_count(self) -> int:
        return len(self.retained_paths)


def _parse_iso_timestamp(raw_ts: str) -> datetime | None:
    if not raw_ts:
        return None
    try:
        parsed = datetime.fromisoformat(raw_ts)
        if parsed.tzinfo is None:
            return parsed.replace(tzinfo=timezone.utc)
        return parsed.astimezone(timezone.utc)
    except ValueError:
        return None


def is_session_completed(state: ReviewSessionState) -> bool:
    """Return True when all actionable artifacts are decided and no comments remain."""
    actionable = state.actionable_items()
    if not actionable:
        return True
    return all(
        item.status != item.status.PENDING and len(item.comments) == 0
        for item in actionable
    )


def prune_session_snapshots(
    store_dir: Path,
    policy: RetentionPolicy,
    dry_run: bool = False,
    now: datetime | None = None,
) -> RetentionReport:
    """Prune persisted session snapshots according to `policy` and return a report."""
    resolved_dir = store_dir.resolve()
    norm = policy.normalized()
    reference_time = (now or datetime.now(timezone.utc)).astimezone(timezone.utc)

    if not resolved_dir.exists() or not resolved_dir.is_dir():
        return RetentionReport(
            store_dir=resolved_dir,
            dry_run=dry_run,
            removed_paths=[],
            retained_paths=[],
        )

    sessions = list_saved_sessions(resolved_dir)
    to_remove: set[Path] = set()

    # 1. Age-based and completion-based eligibility
    age_cutoff: datetime | None = (
        reference_time - timedelta(days=norm.max_age_days)
        if norm.max_age_days is not None
        else None
    )

    for summary in sessions:
        try:
            state = load_session_state(summary.path)
        except SessionStoreError:
            continue

        completed = is_session_completed(state)
        if norm.prune_completed_only and not completed:
            continue

        parsed_ts = _parse_iso_timestamp(summary.saved_at)
        expired_by_age = age_cutoff is not None and parsed_ts is not None and parsed_ts < age_cutoff

        if norm.prune_completed_only and completed:
            if age_cutoff is None or expired_by_age:
                to_remove.add(summary.path)
        elif expired_by_age and not (norm.keep_active_sessions and not completed):
            to_remove.add(summary.path)

    # 2. Count-based retention (`max_sessions` newest-first)
    if norm.max_sessions is not None:
        remaining_newest_first = [s for s in sessions if s.path not in to_remove]
        if norm.keep_active_sessions:
            active_first = sorted(
                remaining_newest_first,
                key=lambda s: (
                    0 if s.pending_actionable > 0 else 1,
                    s.saved_at,
                    s.path.name,
                ),
            )
            # Re-sort strictly newest-first for keeping up to `max_sessions`
            kept_set: set[Path] = set()
            for s in remaining_newest_first:
                if len(kept_set) < norm.max_sessions:
                    kept_set.add(s.path)
            for s in remaining_newest_first:
                if s.path not in kept_set:
                    state = load_session_state(s.path)
                    if is_session_completed(state):
                        to_remove.add(s.path)
                    elif len(kept_set) < norm.max_sessions:
                        kept_set.add(s.path)
                    else:
                        to_remove.add(s.path)
            _ = active_first
        else:
            for s in remaining_newest_first[norm.max_sessions :]:
                to_remove.add(s.path)

    removed_paths: list[Path] = []
    retained_paths: list[Path] = []

    for summary in sessions:
        if summary.path in to_remove:
            if not dry_run:
                try:
                    summary.path.unlink(missing_ok=True)
                except OSError:
                    retained_paths.append(summary.path)
                    continue
            removed_paths.append(summary.path)
        else:
            retained_paths.append(summary.path)

    return RetentionReport(
        store_dir=resolved_dir,
        dry_run=dry_run,
        removed_paths=removed_paths,
        retained_paths=retained_paths,
    )

```

---

## CLI Retention Flags & Unit Tests

### Adding `--prune-max-sessions`, `--prune-age-days`, and `--prune-completed-only` to `src/ez_finisher/cli.py`

```python
parser.add_argument(
    "--prune-max-sessions",
    type=int,
    default=None,
    help="Keep at most N most recent saved review sessions in the workspace store",
)
parser.add_argument(
    "--prune-age-days",
    type=int,
    default=None,
    help="Prune saved review sessions older than N days",
)
parser.add_argument(
    "--prune-completed-only",
    action="store_true",
    help="Restrict pruning to sessions where all actionable artifacts are decided and comment-free",
)

```

When any pruning option is provided, invoke `prune_session_snapshots(store_dir, RetentionPolicy(...))` and print a concise summary of removed and retained snapshots.

### Unit Tests (`tests/test_session_store.py`)

```python
from datetime import datetime, timedelta, timezone
from pathlib import Path

from ez_finisher.cli import build_default_session
from ez_finisher.models import ReviewStatus
from ez_finisher.session_store import (
    RetentionPolicy,
    is_session_completed,
    prune_session_snapshots,
    save_session_state,
)
from ez_finisher.state import ArtifactReviewController


def test_prune_completed_and_max_sessions(tmp_path: Path) -> None:
    store_dir = tmp_path / "sessions"
    base_time = datetime(2026, 12, 14, 12, 0, tzinfo=timezone.utc)

    # Session 1: completed (all actionable items approved, no comments)
    s1 = build_default_session(tmp_path)
    s1.session_id = "sess-completed"
    ArtifactReviewController(s1).approve_all_pending()
    save_session_state(s1, store_dir=store_dir)

    # Session 2: still has pending items
    s2 = build_default_session(tmp_path)
    s2.session_id = "sess-active"
    save_session_state(s2, store_dir=store_dir)

    assert is_session_completed(s1) is True
    assert is_session_completed(s2) is False

    report = prune_session_snapshots(
        store_dir=store_dir,
        policy=RetentionPolicy(prune_completed_only=True),
        dry_run=False,
        now=base_time + timedelta(hours=1),
    )
    assert report.removed_count == 1
    assert report.retained_count == 1
    assert (store_dir / "sess-active.json").exists()
    assert not (store_dir / "sess-completed.json").exists()

```