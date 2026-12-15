## Adding `--prune-sessions` to `ez-finisher` CLI

To allow operators and automation scripts to run session snapshot cleanup directly from the command line without writing a one-off Python snippet, wire `RetentionPolicy` and `prune_session_snapshots` from `src/ez_finisher/session_retention.py` into `src/ez_finisher/cli.py`.

### CLI Options Added

* `--prune-sessions`: Runs snapshot retention pruning against the session store directory (`--session-store-dir` or default `<workspace>/.ez_finisher/sessions`) and exits.
* `--session-store-dir <path>`: Overrides the default `.ez_finisher/sessions` directory when listing or pruning sessions.
* `--max-keep-sessions <int>`: Maximum number of newest session snapshots to retain (default: `25`).
* `--max-age-days <int>`: Age threshold in days beyond which eligible snapshots are pruned (default: `14`; pass a negative value to disable age pruning).
* `--prune-all-sessions`: Prunes old/excess sessions even if `pending_actionable_count > 0` (sets `prune_completed_only=False`; by default only completed sessions with zero pending actionable items are pruned).
* `--dry-run`: Previews which snapshots would be pruned and how many bytes would be freed without deleting any files.

---

## Updated `src/ez_finisher/cli.py`

```python
from __future__ import annotations

import argparse
import sys
from pathlib import Path

from .applier import SafeFilesystemApplier
from .feedback_synthesizer import FeedbackSynthesizer
from .models import ArtifactItem, ArtifactKind, ReviewSessionState
from .session_retention import RetentionPolicy, prune_session_snapshots
from .session_store import (
    default_session_store_dir,
    load_latest_session,
    load_session_state,
    merge_resumed_decisions,
    save_session_state,
)
from .state import ArtifactReviewController
from .ui.app_loop import InteractiveReviewApp
from .ui.keybindings import load_keybindings_config, validate_keybindings_file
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

def _run_prune_sessions_command(args: argparse.Namespace, resolved_workspace: Path) -> int:
store_dir = (
args.session_store_dir.resolve()
if args.session_store_dir is not None
else default_session_store_dir(resolved_workspace)
)
max_age = None if (args.max_age_days is not None and args.max_age_days < 0) else args.max_age_days
policy = RetentionPolicy(
max_keep_sessions=args.max_keep_sessions,
max_age_days=max_age,
prune_completed_only=not args.prune_all_sessions,
dry_run=args.dry_run,
)
report = prune_session_snapshots(store_dir=store_dir, policy=policy)

```
mode_label = "DRY RUN" if report.dry_run else "APPLIED"
print(
    f"[{mode_label}] Session store: {report.store_dir} | "
    f"kept={len(report.kept_paths)} pruned={report.pruned_count} "
    f"freed_bytes={report.freed_bytes} errors={len(report.errors)}"
)
for rec in report.pruned_records:
    completed_tag = "completed" if rec.is_completed else "in-progress"
    print(f"  - pruned {rec.session_id} ({completed_tag}, {rec.freed_bytes}B): {rec.reason}")
for err in report.errors:
    print(f"  - error: {err}")

return 2 if report.errors else 0

```

def main() -> None:
parser = argparse.ArgumentParser(prog="ez-finisher", description="Interactive artifact review & applier")
parser.add_argument("--workspace", type=Path, default=Path("."), help="Target repository workspace path")
parser.add_argument("--staged", type=Path, default=None, help="Optional directory containing staged agent artifacts")
parser.add_argument("--export", type=Path, default=None, help="Optional path to write JSON review decisions")
parser.add_argument("--apply", action="store_true", help="Apply approved, comment-free edits to workspace")
parser.add_argument("--dry-run", action="store_true", help="Simulate applying edits or pruning without mutating disk")
parser.add_argument(
"--allow-commented",
action="store_true",
help="Allow applying approved artifacts even if line comments remain",
)
parser.add_argument(
"--revision-prompt",
type=Path,
default=None,
help="Optional path to write synthesized Markdown revision prompt for rejected/commented artifacts",
)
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
parser.add_argument(
"--session-store-dir",
type=Path,
default=None,
help="Optional directory for persisted session snapshots (defaults to /.ez_finisher/sessions)",
)
parser.add_argument(
"--prune-sessions",
action="store_true",
help="Prune old or completed session snapshots according to retention policy and exit",
)
parser.add_argument(
"--max-keep-sessions",
type=int,
default=25,
help="Maximum number of newest session snapshots to keep when pruning (default: 25)",
)
parser.add_argument(
"--max-age-days",
type=int,
default=14,
help="Prune session snapshots older than this many days; use -1 to disable age limit (default: 14)",
)
parser.add_argument(
"--prune-all-sessions",
action="store_true",
help="Allow pruning sessions even if they still have pending actionable artifacts",
)
parser.add_argument(
"--keybindings-config",
type=Path,
default=None,
help="Optional path to a custom keybindings TOML file overriding config/default_keybindings.toml",
)
parser.add_argument(
"--check-keybindings",
action="store_true",
help="Validate keybindings TOML configuration, print resolved shortcuts, and exit",
)
parser.add_argument("--non-interactive", action="store_true", help="Print picker summary without starting TUI")
args = parser.parse_args()

```
resolved_workspace = args.workspace.resolve()

if args.check_keybindings:
    validation_report = validate_keybindings_file(
        override_path=args.keybindings_config,
        workspace_root=resolved_workspace,
    )
    print(validation_report.format_summary())
    if not validation_report.is_valid:
        sys.exit(2)
    return

if args.prune_sessions:
    exit_code = _run_prune_sessions_command(args, resolved_workspace)
    if exit_code != 0:
        sys.exit(exit_code)
    return

kb_config = load_keybindings_config(
    override_path=args.keybindings_config,
    workspace_root=resolved_workspace,
)

state = (
    load_workspace_artifacts(resolved_workspace, staged_dir=args.staged)
    if args.staged is not None
    else build_default_session(resolved_workspace)
)

store_dir = (
    args.session_store_dir.resolve()
    if args.session_store_dir is not None
    else default_session_store_dir(resolved_workspace)
)
if args.resume_session is not None:
    resumed = load_session_state(args.resume_session)
    state = merge_resumed_decisions(state, resumed) if args.staged is not None else resumed
elif args.resume_latest:
    latest = load_latest_session(store_dir)
    if latest is not None:
        state = merge_resumed_decisions(state, latest) if args.staged is not None else latest

controller = ArtifactReviewController(state)

if args.non_interactive:
    print(render_picker_header(state))
    for item in state.actionable_items():
        print(f"  [{item.status.value}] {item.relative_path}")
else:
    tui = InteractiveReviewApp(
        state=state,
        keybindings_config=kb_config,
        session_snapshot_path=args.save_session,
    )
    state = tui.run()
    controller = ArtifactReviewController(state)

if args.export:
    controller.export_payload(args.export)
    print(f"Exported review state to {args.export}")

if args.save_session is not None:
    saved_path = save_session_state(state, snapshot_path=args.save_session)
    print(f"Saved session state to {saved_path}")

if args.revision_prompt is not None:
    bundle = FeedbackSynthesizer().synthesize(state)
    args.revision_prompt.parent.mkdir(parents=True, exist_ok=True)
    args.revision_prompt.write_text(bundle.markdown_prompt, encoding="utf-8")
    print(f"Wrote revision prompt to {args.revision_prompt}")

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

---

## CLI Pruning Tests (`tests/test_cli_prune_sessions.py`)

```python
import os
import subprocess
import sys
from datetime import datetime, timedelta, timezone
from pathlib import Path

from ez_finisher.cli import build_default_session
from ez_finisher.session_store import save_session_state
from ez_finisher.state import ArtifactReviewController


def test_cli_prune_sessions_dry_run_and_apply(tmp_path: Path) -> None:
    store_dir = tmp_path / "sessions"
    now = datetime.now(timezone.utc)
    old_ts = (now - timedelta(days=30)).timestamp()

    s1 = build_default_session(tmp_path)
    s1.session_id = "completed-expired"
    ArtifactReviewController(s1).approve_all_pending()
    p1 = save_session_state(s1, snapshot_path=store_dir / "completed_expired.json")
    os.utime(p1, (old_ts, old_ts))

    s2 = build_default_session(tmp_path)
    s2.session_id = "pending-recent"
    p2 = save_session_state(s2, snapshot_path=store_dir / "pending_recent.json")

    dry = subprocess.run(
        [
            sys.executable,
            "-m",
            "ez_finisher.cli",
            "--workspace",
            str(tmp_path),
            "--prune-sessions",
            "--session-store-dir",
            str(store_dir),
            "--max-keep-sessions",
            "5",
            "--max-age-days",
            "14",
            "--dry-run",
        ],
        capture_output=True,
        text=True,
        check=False,
    )
    assert dry.returncode == 0
    assert "[DRY RUN]" in dry.stdout
    assert "pruned=1" in dry.stdout
    assert p1.exists()

    live = subprocess.run(
        [
            sys.executable,
            "-m",
            "ez_finisher.cli",
            "--workspace",
            str(tmp_path),
            "--prune-sessions",
            "--session-store-dir",
            str(store_dir),
            "--max-keep-sessions",
            "5",
            "--max-age-days",
            "14",
        ],
        capture_output=True,
        text=True,
        check=False,
    )
    assert live.returncode == 0
    assert "[APPLIED]" in live.stdout
    assert "pruned=1" in live.stdout
    assert not p1.exists()
    assert p2.exists()

```# Reviewing Artifacts and Co-Steering Engineering Workflows

Auditing generated code, reviewing implementation proposals, attaching line-level feedback comments, and verifying visual media assets before applying edits to your local filesystem establishes a disciplined verification boundary between autonomous coding agents and your working repository. Rather than letting an agent write changes directly to disk without human oversight—or forcing yourself to reconstruct design rationale from sprawling, interleaved tool logs—`ez_finisher` treats every deliverable as a structured review checkpoint. Whether an agent proposes a new service module, rewrites a data ingestion worker, drafts a multi-stage rollout plan, or produces architecture diagrams and runtime screenshots, you can inspect each item methodically, anchor specific feedback to exact lines, and control exactly what gets applied or revised.

## Collaboration and Co-Steering Across Long-Running Tasks

An **artifact** is a coherent, structured deliverable created by an agent to accomplish its task and communicate its progress, design choices, architectural trade-offs, and reasoning. Artifacts include rich Markdown documents (such as implementation plans, release notes, operational runbooks, and architecture overviews), unified code diffs, embedded Mermaid diagrams, and visual media assets (such as `.png`, `.jpg`, `.jpeg`, `.webp`, `.svg`, `.mp4`, and `.webm` files).

As autonomous agents operate with higher autonomy over longer horizons and multi-step engineering workflows, artifacts enable asynchronous collaboration:

* **Milestone-based oversight**: You do not need to watch every intermediate tool execution synchronously while an agent searches repositories, drafts modules, or runs checks. Instead, you review coherent deliverables at meaningful checkpoints.
* **Targeted course correction**: Because autonomous agents can occasionally drift from requirements, over-engineer abstractions, or miss edge cases, the artifact workflow acts as a high-leverage co-steering mechanism. Depending on your session configuration, the agent pauses at milestones so you can inspect proposed plans or code edits, attach inline comments, and redirect the agent before any changes are physically written to your local filesystem.
* **Separation of inspection, revision, and application**: Review decisions (`pending`, `approved`, `rejected`), line-level comments (`💬`), revision prompts, and atomic filesystem writes remain cleanly separated so approved, comment-free work can move forward while rejected or commented items are refined.

The terminal UI partitions these assets into two primary interactive layers:

* **Artifact picker overlay**: A high-level checklist menu containing review status markers, `new` file indicators, inline row actions (`open`, `approve`, `reject`), quick 12-line preview toggles, bulk actions, and collapsible folders or drawers.
* **Artifact detail viewer**: A full-screen code and document audit interface supporting inline line-level commenting, line-number gutters, scroll position indicators, and multi-mode diagram rendering with zoom scaling.

---

## Overview of `/artifact`

When the agent produces or modifies files, a notification updates in your TUI status bar (`/artifact to review`). Press `ctrl+r` inside the prompt box to open the full-screen **Artifact Picker** panel. The header reports the total artifact count alongside remaining required actions, and each row displays its review status marker (`[ ]` for pending, `[✓ approved]` once approved, or `[✗ rejected]` once rejected), a `new` prefix when the target file does not yet exist in the workspace, and its relative path.

```text
                                                                                              10 artifacts · /artifact to review
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
>
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
Action required (10 left)
› [ ] new release_notes.md   open  approve reject
  utils.py
  [ ] new performance_report.md
  api_client.py
  config_manager.py
  [ ] new user_guide.md
  run_tests.py
  data_processor.py
  [ ] new system_architecture.md
  [ ] new project_overview.md

Keyboard: ↑/↓ Navigate  y/n Approve/reject  shift+a Approve all  p Preview  esc Done

```

### Interaction Keybindings

Audit the file checklist using the following dedicated panel controls:

| Key | TUI Command | Action Behavior |
| --- | --- | --- |
| **`↑`** / **`↓`** | `nav.scroll_line` | Scrolls highlighted selections up and down through the list of entries (`j`/`k` are also supported in default configurations). |
| **`h`** / **`l`** | `nav.switch_button` | Focuses and toggles between inline row buttons: **open**, **approve**, and **reject** (Left/Right arrows also supported). |
| **`p`** | `confirm.preview` | Toggles a **quick inline file preview**. This opens a 12-line truncated and indented code or diff block preview directly under the selected row. |
| **`y`** | `confirm.approve` | Instantly approves the highlighted file. The status marker updates to a green checkmark (`✓ approved`). |
| **`n`** | `confirm.reject` | Instantly rejects the highlighted file. The status marker updates to a red cross (`✗ rejected`). |
| **`Shift+A`** | `confirm.approve_all` | Bulk-approves all pending actionable files in one action. |
| **`Shift+R`** | `confirm.reject_all` | Bulk-rejects all pending actionable files in one action. |
| **`Enter`** | `nav.confirm` | Executes the active focused button (`open`, `approve`, or `reject`), toggles the **Media** drawer when focused on the drawer header, or launches a media asset in the OS viewer. |
| **`Esc`** | `nav.escape` | Saves your active review state, submits approvals, rejections, and comments back to the agent thread, and returns focus to the prompt box. |

### Code Files and Visual Media

To organize workspace assets cleanly and keep code approvals focused, the picker separates files by format type:

* **Actionable code files**: Standard programming code, configuration files, and plan or report Markdown files that require explicit approvals (`approved`, `rejected`, or `pending`) and support inline line-level comments.
* **Collapsible media drawer**: Visual asset files (such as `.png`, `.jpg`, `.jpeg`, `.webp`, `.svg`, `.mp4`, or `.webm` media) are grouped into a dedicated **Media** drawer header (`▸ Media (...)` when collapsed, `▾ Media (...)` when expanded). Use the following actions to interact with media items:
* Highlight the **Media** header row and press `Enter` to expand or collapse the drawer list.
* Highlight a specific media item and press `Enter` to open the file inside your operating system’s native media viewer.



---

## Viewing an Artifact

To launch a close audit of a file’s code structure, diff, or proposed logic, select `open` (or press `Enter` directly on a highlighted code or document row) to open the **Artifact Detail Viewer**. The top status bar shows the active file path along with scroll percentage, current cursor line (`L<line>`), visible line range (`start-end/total`), review status, Mermaid rendering mode, and zoom level.

```text
implementation_plan.md
>   1      Implementation Plan: Alpha-Centauri Telemetry Scaling Engine
    2
    3     This document provides a highly detailed, step-by-step engineering implementation plan to upgrade the Alpha-Centauri
    4     telemetry ingestion pipeline. It outlines current gaps, proposed architecture improvements, execution timelines, risks,
    5     and verification procedures.
    6     ──────
    7     ## 1. Executive Summary
    8
    9     As sensor deployments scale from 100 to 10,000 active nodes, the existing synchronous Python-based ingestion system (
   10     data_processor.py ) faces critical CPU and write latency bottlenecks.
   11
   12     This implementation plan details the migration to an asynchronous, remote-buffered pipeline utilizing distributed
   13     message
   14     queues, multi-threaded worker pools, and an optimized column-oriented storage layer.
   15     ──────
   16     ## 2. Current Architecture vs. Target Architecture
   17
   18     ### Gap Analysis
   19
   20      Feature    | Existing (v1.2)   | Target (v2.0)     | Gap to Resolve
   21     ------------|-------------------|-------------------|---------------------------
   22      Concurrency| Sync, 1-thread    | Async, concurrent | Cannot scale peak bursts
   23      Buffer     | None (direct API) | Message Queue     | Outage data loss
   24      Storage    | Flat JSON         | Columnar CNS      | Slow queries, high consumption
   25      Config     | Load on launch    | Dynamic polling   | Requires restarts to update
   26
   27     ### Architectural Schema
   28
   29         Ingestion Layer │ Buffering Layer │ Processing Layer │ Storage Layer
   30
   31         ┌────────────┐    ┌────────────┐
   32         │ "Sensor 1" │    │ "Sensor 2" │
   33         └────────────┘    └────────────┘
   34              │ HTTP POST          │ HTTP POST
   35              ▼                    ▼
   36         ┌─────────────────┐
   37         │ "Load Balancer" │
   38         └─────────────────┘
   39                   │
   40                   ▼
   41         ┌───────────────────────┐    ┌───────────────────────┐
   42         │ "Ingestion Gateway A" │    │ "Ingestion Gateway B" │
   43         └───────────────────────┘    └───────────────────────┘
   44                      │ Publish                   │ Publish
   45                      ▼                           ▼
   46         ┌─────────────────────────────┐
   47         │ "Distributed Message Queue" │
   48         └─────────────────────────────┘
   49                           │ Stream Consume
   50                           ▼
   51         ┌────────────────────┐    ┌────────────────────┐
   52         │ "Worker Process 1" │    │ "Worker Process 2" │
   53         └────────────────────┘    └────────────────────┘
   54                      │ Read Config                │ Read Config
   55                      ▼                            ▼
   56         ┌──────────────────────────┐    ┌──────────────────────────┐
   57         │ "Dynamic Config Service" │    │ "Columnar Storage (CNS)" │
   [0%  L1  1-57/135]

  ↑/↓ scroll · pgup/pgdown page · shift+g bottom · g top · c comment · m raw mermaid · ctrl+=/ctrl+- zoom 100%
  l hide lines · esc close

```

### Auditing and Navigation

Use the following keyboard shortcuts to navigate the detail viewer:

* **Scrolling**: Scroll page-by-page with `PageUp`/`PageDown` or line-by-line using `j`/`k` (or standard arrow keys).
* **Boundary jump**: Press `g` to jump to the top of the file (line 1), and `Shift+G` to jump directly to the bottom line.
* **Toggle gutter**: Press `l` to toggle the line number gutter on and off for a cleaner presentation of raw code or dense Markdown tables.

### Granular Line Commenting

If a specific block of code or architectural step requires correction, follow these steps:

1. Navigate and position your cursor on the target line (`j`/`k` or `↑`/`↓`).
2. Press `c` to open an inline, multi-line text editor buffer attached directly to that line.
3. Draft your descriptive feedback—such as missing error handling, concurrency bounds, backpressure rules, or test assertions—and press `Esc` to save and submit the comment (`💬` marks the line and displays your note below it; `Ctrl+C` cancels without saving).
4. To delete your active feedback, position your cursor on the commented line and press `d` (or clear the buffer text and press `Esc`).

### Custom Mermaid Diagram Rendering

If the active document contains structured system flowcharts, sequence flows, database relationships, or architectural layouts, use the following controls:

* **Cycle render modes (`m`)**: Press `m` to cycle through the following visual rendering modes, automatically emitting Kitty cleanup (`a=d`) when leaving Kitty graphics mode:
* **Kitty graphics image**: Renders diagrams natively as inline graphics within Kitty-compatible terminal emulators using chunked APC escape sequences positioned relative to the cursor.
* **ASCII box art** (default): Renders diagrams as clean, high-performance text art compatible with all shells and multiplexers.
* **Raw code**: Shows the raw Markdown code block fences (````mermaid`).


* **Zooming graphics**: When Kitty graphics image mode is active, press `ctrl+=` to zoom in and scale up the image or cell geometry, and `ctrl+-` to zoom out.

Press `Esc` to close the detail viewer, clear active inline graphics, and return to the primary picker checklist.

---

## CLI Session Pruning (`--prune-sessions`)

To prune old or completed review snapshots from the CLI without writing a one-off script, `src/ez_finisher/cli.py` can expose `--prune-sessions` alongside `--max-keep-sessions`, `--max-age-days`, `--prune-all-states`, and `--dry-run`, delegating directly to `RetentionPolicy` and `prune_session_snapshots(...)` in `src/ez_finisher/session_retention.py`.

### CLI Arguments & Execution Behavior

* `--prune-sessions`: Runs a retention sweep over the workspace's session store directory (`.ez_finisher/sessions` by default) and prints a structured pruning report.
* `--max-keep-sessions <int>` (default: `25`): Retains the `N` most recent session snapshots and prunes older snapshots beyond that count limit.
* `--max-age-days <int>` (default: `14`): Treats snapshots older than `<int>` days (relative to UTC `now`) as expired candidates.
* `--prune-all-states`: Sets `prune_completed_only=False` so age and count limits apply even to sessions that still have pending actionable items (by default, only sessions with `pending_actionable_count == 0` are pruned).
* `--dry-run`: Previews which session snapshots would be pruned and how many bytes would be freed without deleting any files from disk.

### Wiring `--prune-sessions` into `src/ez_finisher/cli.py`

```python
from datetime import datetime, timezone

from .session_retention import RetentionPolicy, prune_session_snapshots

# Inside main() argument parser:
parser.add_argument(
    "--prune-sessions",
    action="store_true",
    help="Prune old or completed review session snapshots according to retention policy",
)
parser.add_argument(
    "--max-keep-sessions",
    type=int,
    default=25,
    help="Maximum number of most-recent session snapshots to keep (default: 25)",
)
parser.add_argument(
    "--max-age-days",
    type=int,
    default=14,
    help="Prune session snapshots older than this many days (default: 14)",
)
parser.add_argument(
    "--prune-all-states",
    action="store_true",
    help="Allow pruning sessions that still have pending items (default prunes completed sessions only)",
)

# Inside main() after resolving `resolved_workspace` and `store_dir`:
if args.prune_sessions:
    policy = RetentionPolicy(
        max_keep_sessions=args.max_keep_sessions,
        max_age_days=args.max_age_days,
        prune_completed_only=not args.prune_all_states,
        dry_run=args.dry_run,
    )
    retention_report = prune_session_snapshots(
        store_dir=store_dir,
        policy=policy,
        now=datetime.now(timezone.utc),
    )
    mode_label = "DRY RUN" if retention_report.dry_run else "PRUNED"
    print(
        f"[{mode_label}] store={retention_report.store_dir} | "
        f"kept={len(retention_report.kept_paths)} | "
        f"pruned={retention_report.pruned_count} | "
        f"freed_bytes={retention_report.freed_bytes} | "
        f"errors={len(retention_report.errors)}"
    )
    for record in retention_report.pruned_records:
        completed_tag = "completed" if record.is_completed else "pending"
        print(f"  - {record.session_id} [{completed_tag}] ({record.freed_bytes}B): {record.reason}")
    for err in retention_report.errors:
        print(f"  - [ERROR] {err}")
    return

```

### Example CLI Invocations

```bash
# Preview which completed sessions older than 14 days (beyond top 25) would be removed
ez-finisher --workspace . --prune-sessions --dry-run

# Prune completed sessions older than 7 days, keeping at most 15 snapshots
ez-finisher --workspace . --prune-sessions --max-keep-sessions 15 --max-age-days 7

# Prune both completed and unfinished sessions older than 30 days beyond the top 10
ez-finisher --workspace . --prune-sessions --max-keep-sessions 10 --max-age-days 30 --prune-all-states

```