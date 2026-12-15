## Reviewing Artifacts & Co-Steering Architecture

Auditing generated code, reviewing implementation proposals, attaching line-level feedback comments, and verifying visual media assets before applying edits to your local filesystem creates a disciplined verification boundary between autonomous coding agents and your working repository. By separating **review and decision state** (`ReviewSessionState`, `ArtifactReviewController`, `FeedbackSynthesizer`, `ThreadSubmissionFormatter`) from **physical disk mutation** (`SafeFilesystemApplier`, `diff_parser`), `ez_finisher` ensures that code changes, architectural plans, diagrams, and media assets are vetted intentionally before modifying project files.

### Collaboration and Co-Steering Across Long-Running Tasks

An **artifact** is a structured deliverable produced by an agent to communicate progress, design choices, trade-offs, and proposed edits in a coherent form. Artifacts include Markdown outlines (such as implementation plans, release notes, and architectural specifications), unified diffs, embedded Mermaid diagrams, and visual media files (`.png`, `.jpg`, `.jpeg`, `.webp`, `.svg`, `.mp4`, `.webm`).

As autonomous agents operate over longer horizons and multi-step engineering workflows, artifacts support asynchronous co-steering:

* **Milestone-level review**: Instead of inspecting every intermediate tool call synchronously, you evaluate cohesive deliverables at key checkpoints.
* **Targeted feedback rather than full restarts**: When an agent proposes a module that misses an edge case or an implementation plan that lacks a rollback check, you can reject that artifact or leave line-anchored comments while approving healthy deliverables.
* **Safe workspace application**: Approved, comment-free artifacts can be applied atomically to your workspace (`SafeFilesystemApplier`) while rejected or commented artifacts feed directly into a structured revision prompt (`FeedbackSynthesizer`).

The TUI divides review workflows into two primary layers:

* **Artifact picker overlay (`/artifact`)**: A checklist view displaying review status markers (`[ ]`, `[✓ approved]`, `[✗ rejected]`), `new` file tags, inline row buttons (`open`, `approve`, `reject`), 12-line inline previews (`p`), bulk approval/rejection (`Shift+A` / `Shift+R`), and a collapsible **Media** drawer.
* **Artifact detail viewer**: A full-screen inspection view with numbered lines (or a toggleable line gutter via `l`), cursor tracking (`L<line>`), scroll percentages, inline multi-line comment editing (`c` and `d`), and multi-mode Mermaid diagram rendering (`m` across `ascii`, `kitty`, and `raw`) with zoom scaling (`ctrl+=` / `ctrl+-`).

---

## Overview of `/artifact`

When an agent stages or modifies artifacts, `/artifact to review` appears in the status bar and `ctrl+r` opens the **Artifact Picker** checklist.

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

### Picker Keybindings

| Key | TUI Command | Action Behavior |
| --- | --- | --- |
| **`↑`** / **`↓`** (or **`k`** / **`j`**) | `nav.scroll_line` | Scrolls selection up and down through entries. |
| **`h`** / **`l`** (or **`←`** / **`→`**) | `nav.switch_button` | Cycles focus across inline row buttons: **open**, **approve**, and **reject**. |
| **`p`** | `confirm.preview` | Toggles a 12-line truncated, indented preview beneath the selected artifact row. |
| **`y`** | `confirm.approve` | Marks the selected artifact as approved (`✓ approved`). |
| **`n`** | `confirm.reject` | Marks the selected artifact as rejected (`✗ rejected`). |
| **`Shift+A`** | `confirm.approve_all` | Bulk-approves all pending actionable artifacts. |
| **`Shift+R`** | `confirm.reject_all` | Bulk-rejects all pending actionable artifacts. |
| **`Enter`** | `nav.confirm` | Runs the focused row button, toggles the **Media** drawer header, or launches a media asset in the OS viewer. |
| **`Esc`** | `nav.escape` | Emits pending Kitty cleanup (`a=d`), persists session state (if configured), packages the thread submission payload, and exits the picker. |

### Actionable Files vs. Collapsible Media Drawer

* **Actionable code and plan files**: Code, configuration, and Markdown plans/reports that receive explicit review decisions (`pending`, `approved`, `rejected`) and support line-level comments.
* **Collapsible media drawer**: Visual assets (`.png`, `.jpg`, `.jpeg`, `.webp`, `.svg`, `.mp4`, `.webm`) group under `▸ Media (...)` (collapsed) or `▾ Media (...)` (expanded). Press `Enter` on the header to toggle expansion, or press `Enter` on a media item to open it in the native OS viewer.

---

## Viewing an Artifact & Detail Viewer Controls

Selecting `open` (or pressing `Enter` when `open` is focused) opens the **Artifact Detail Viewer** for full-file inspection, line commenting, and diagram rendering.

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

* **Navigation**: Scroll line-by-line with `j`/`k` or `↑`/`↓`, page with `PageUp`/`PageDown`, jump to line 1 with `g`, jump to the end with `Shift+G`, and toggle line numbers with `l`.
* **Line commenting**: Move to a line and press `c` to open the inline comment editor (`Esc` saves and attaches a `💬` marker; `Ctrl+C` cancels). Press `d` on a commented line to remove its comment.
* **Mermaid rendering & zoom**: Press `m` to cycle through **ASCII box art**, **Kitty graphics image** (with automatic `a=d` cleanup on mode switch or exit), and **Raw code**. In Kitty mode, press `ctrl+=` and `ctrl+-` to adjust zoom (`50%`–`250%`).

---

## Customizing `config/default_keybindings.toml`

`InteractiveReviewApp` loads shortcuts via `load_keybindings_config(...)` in `src/ez_finisher/ui/keybindings.py` and validates them with `--check-keybindings`. Below are three practical customization profiles for different workflows.

### Example 1: Ergonomic Single-Handed / Arrow-Centric Review Profile

Useful when you prefer `space` for quick inline previews, `a` to approve, `x` to reject, and `M` / `Z` for diagram mode and zoom shortcuts without collisions:

```toml
[meta]
profile = "ergonomic_fast_triage"
status_bar_hint = "/artifact to review"
quick_open_shortcut = "ctrl+r"

[picker]
scroll_up = ["up", "k"]
scroll_down = ["down", "j"]
switch_button_left = ["left", "h"]
switch_button_right = ["right", "l"]
toggle_preview = ["space", "p"]
approve_item = ["a", "y"]
reject_item = ["x", "n"]
approve_all = ["shift+a"]
reject_all = ["shift+r"]
confirm_action = ["enter"]
close_and_submit = ["escape"]

[detail_viewer]
scroll_up = ["up", "k"]
scroll_down = ["down", "j"]
page_up = ["pageup", "ctrl+u"]
page_down = ["pagedown", "ctrl+d"]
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

### Example 2: Remote SSH / Multiplexer-Safe Profile

When running over SSH or inside terminal multiplexers where `ctrl+=` or `ctrl+-` may be intercepted by the host window manager or multiplexer, map zoom controls to explicit keys (`+` and `-`) and keep `ascii` or `raw` Mermaid modes handy:

```toml
[meta]
profile = "ssh_mux_safe"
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
zoom_in = ["+", "ctrl+="]
zoom_out = ["-", "ctrl+-"]
close_viewer = ["escape"]

```

### Validating Custom Keybindings from the CLI

Run `--check-keybindings` with `--keybindings-config` to verify there are no TOML syntax errors, unknown action keys, empty binding lists, or duplicate shortcut collisions within `[picker]` or `[detail_viewer]`:

```bash
ez-finisher --check-keybindings --keybindings-config config/custom_keybindings.toml

```

---

## Configuring Session Retention Policies for Long-Running Projects

Over weeks of iterative feature work, agent migrations, and refactorings, `.ez_finisher/sessions` can accumulate dozens of JSON snapshots. `RetentionPolicy` and `prune_session_snapshots(...)` in `src/ez_finisher/session_retention.py` let you keep recent or still-pending reviews while automatically pruning old or completed snapshots.

### Policy Parameters Explained

| Parameter | Type | Default | Behavior in Long-Running Projects |
| --- | --- | --- | --- |
| `max_keep_sessions` | `int` | `25` | Retains at most `N` newest snapshots (sorted by `saved_at` timestamp); older entries beyond rank `N` become pruning candidates. |
| `max_age_days` | `int | None` | `14` | Marks snapshots older than `max_age_days` days relative to the reference clock (`now`) as expired candidates; set to `None` to disable age-based expiration. |
| `prune_completed_only` | `bool` | `True` | When `True`, only snapshots with `pending_actionable_count == 0` (all actionable items approved or rejected) are eligible for pruning, protecting unfinished reviews. Set to `False` to enforce strict age/count bounds across all snapshots. |
| `dry_run` | `bool` | `False` | When `True`, evaluates candidates and populates `RetentionReport.pruned_records` and `freed_bytes` without deleting files from disk. |

### Example 1: Conservative Long-Running Feature Branch Policy

Keeps up to **40** snapshots and expires snapshots older than **21 days**, but **only prunes completed sessions** (`prune_completed_only=True`) so any review with remaining `pending` items stays intact until finished:

```python
from datetime import datetime, timezone
from pathlib import Path

from ez_finisher.session_retention import RetentionPolicy, prune_session_snapshots
from ez_finisher.session_store import default_session_store_dir

workspace = Path("/workspace/alpha-centauri")
store_dir = default_session_store_dir(workspace)

policy = RetentionPolicy(
    max_keep_sessions=40,
    max_age_days=21,
    prune_completed_only=True,
    dry_run=False,
)

report = prune_session_snapshots(
    store_dir=store_dir,
    policy=policy,
    now=datetime.now(timezone.utc),
)

print(
    f"Kept={len(report.kept_paths)} | Pruned={report.pruned_count} | "
    f"Freed={report.freed_bytes} bytes | Errors={len(report.errors)}"
)
for record in report.pruned_records:
    print(f"  - {record.session_id} ({record.path.name}): {record.reason}")

```

### Example 2: High-Frequency CI / Agent Sandbox Cleanup (Dry-Run First)

In ephemeral agent sandboxes or automated pipelines where many short-lived review checkpoints are saved each day, you can run a dry-run audit first (`dry_run=True`), inspect what will be removed, and then prune snapshots older than **7 days** while capping retention at **10** sessions:

```python
from pathlib import Path

from ez_finisher.session_retention import RetentionPolicy, prune_session_snapshots

store_dir = Path("/tmp/agent-sandboxes/run-42/.ez_finisher/sessions")

preview_policy = RetentionPolicy(
    max_keep_sessions=10,
    max_age_days=7,
    prune_completed_only=False,
    dry_run=True,
)
preview = prune_session_snapshots(store_dir=store_dir, policy=preview_policy)
print(f"[DRY RUN] Would prune {preview.pruned_count} sessions ({preview.freed_bytes} bytes)")

apply_policy = RetentionPolicy(
    max_keep_sessions=10,
    max_age_days=7,
    prune_completed_only=False,
    dry_run=False,
)
applied = prune_session_snapshots(store_dir=store_dir, policy=apply_policy)
print(f"[APPLIED] Pruned {applied.pruned_count} sessions ({applied.freed_bytes} bytes)")

```

### Example 3: Combining Session Persistence, Revision Synthesis, and Safe Apply

A typical end-to-end post-review pipeline combines saving a resumable snapshot, generating a Markdown revision prompt for rejected or commented artifacts, and atomically applying approved, comment-free edits:

```python
from pathlib import Path

from ez_finisher.applier import SafeFilesystemApplier
from ez_finisher.feedback_synthesizer import FeedbackSynthesizer
from ez_finisher.session_retention import RetentionPolicy, prune_session_snapshots
from ez_finisher.session_store import default_session_store_dir, save_session_state
from ez_finisher.submission_payload import ThreadSubmissionFormatter


def finalize_review_turn(state, workspace: Path) -> str:
    store_dir = default_session_store_dir(workspace)
    save_session_state(state, store_dir=store_dir)

    submission = ThreadSubmissionFormatter(include_diffs=False).format_payload(state)
    revision_bundle = FeedbackSynthesizer().synthesize(state)

    applier = SafeFilesystemApplier(
        workspace_root=workspace,
        allow_commented=False,
        dry_run=False,
    )
    apply_report = applier.apply_session(state)

    prune_session_snapshots(
        store_dir=store_dir,
        policy=RetentionPolicy(max_keep_sessions=30, max_age_days=14, prune_completed_only=True),
    )

    if revision_bundle.revision_briefs:
        return revision_bundle.markdown_prompt
    return (
        f"Applied {apply_report.applied_count} approved artifact(s) "
        f"({submission.summary.rejected_count} rejected, {submission.summary.pending_count} pending).\n"
    )

```