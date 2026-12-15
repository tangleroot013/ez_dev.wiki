# Reviewing artifacts

Audit generated code, review implementation proposals, attach line-level feedback comments, and verify visual media assets before applying edits to your local filesystem. By separating inspection and decision-making from physical disk writes, `ez_finisher` gives you a deliberate verification gate between autonomous agent execution and your working repository. Whether an agent proposes a new service module, rewrites a data ingestion loop, drafts a multi-stage rollout plan, or generates architecture diagrams and runtime screenshots, you can examine every change systematically, pinpoint exact lines that need refinement, and decide what moves forward.

## Collaboration and co-steering

An **artifact** is a structured deliverable created by the agent to accomplish its task and communicate its progress, architectural choices, and thinking to you. Artifacts include rich Markdown outlines (such as implementation plans, release notes, and operational runbooks), unified code diffs, architecture diagrams, and visual media files. Rather than forcing you to piece together intent from raw terminal logs or dozens of tool invocations, artifacts package related changes into coherent units designed for human judgment.

As agents work with higher autonomy over longer periods and across multi-file refactoring tasks, artifacts enable asynchronous collaboration. You do not need to carefully monitor every individual tool execution synchronously while an agent searches files, runs test suites, or drafts boilerplate. Instead, you review high-level deliverables at key milestones—evaluating whether the proposed approach fits your codebase conventions, satisfies edge cases, and avoids unnecessary complexity.

Because autonomous agents can occasionally go off-course, over-engineer abstractions, or hallucinate solutions, the artifact workflow serves as a critical interactive co-steering mechanism. Depending on your configuration, the agent pauses at intermediate milestones, allowing you to inspect proposed plans or code edits, provide inline comments, and redirect the agent before any changes are physically written to your local filesystem. If a proposed plan misses a concurrency constraint or a helper function introduces an unsafe assumption, you can reject the specific artifact or leave line-anchored feedback so the agent revises only what is needed while preserving approved work.

The TUI partitions these assets into two interactive layers so rapid triage and deep line-by-line inspection each have dedicated screen real estate:

* **Artifact picker overlay**: A high-level checklist menu containing review status markers, quick preview toggles, bulk actions, and collapsible folders. It is optimized for scanning a batch of modified and newly created files, triaging straightforward changes quickly, expanding inline previews on demand, and jumping straight into files that need closer scrutiny.
* **Artifact detail viewer**: A full-screen code audit interface supporting inline commenting, syntax highlighting, line-number gutters, and diagram scaling. It provides an uncluttered reading surface with cursor tracking, scroll position indicators, multi-line comment buffers, and configurable diagram rendering modes.

## Overview of /artifact

When the agent produces or modifies files, a notification updates in your TUI status bar (`/artifact to review`). Press `ctrl+r` inside the prompt box to open the full-screen **Artifact Picker** panel. The header tracks the total number of queued artifacts alongside remaining required actions, while each row displays its review state (`[ ]` for pending, `✓ approved` once approved, or `✗ rejected` once rejected), a `new` tag when the file does not yet exist in the workspace, and its relative workspace path.

```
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

### Interaction keybindings

Audit the file checklist using the following dedicated panel controls:

| Key | TUI Command | Action Behavior |
| --- | --- | --- |
| **`↑`** / **`↓`** | `nav.scroll_line` | Scrolls highlighted selections up and down through the list of entries (`j`/`k` are also supported in default configurations). |
| **`h`** / **`l`** | `nav.switch_button` | Focuses and toggles between inline row buttons: **open**, **approve**, and **reject** (Left/Right arrows also supported). |
| **`p`** | `confirm.preview` | Toggles a **quick inline file preview**. This opens a 12-line truncated and indented code block preview directly under the selected row so you can inspect imports, signatures, or diff hunks without leaving the checklist. |
| **`y`** | `confirm.approve` | Instantly approves the highlighted file. The status marker updates to a green checkmark (`✓ approved`). |
| **`n`** | `confirm.reject` | Instantly rejects the highlighted file. The status marker updates to a red cross (`✗ rejected`). |
| **`Shift+A`** | `confirm.approve_all` | Bulk-approves all pending actionable files in one action when a batch of changes looks sound. |
| **`Shift+R`** | `confirm.reject_all` | Bulk-rejects all pending actionable files in one action when an entire milestone direction needs to be discarded. |
| **`Enter`** | `nav.confirm` | Executes the active focused button (`open`, `approve`, or `reject`), toggles the **Media** drawer when focused on the drawer header, or launches a media asset in the OS viewer. |
| **`Esc`** | `nav.escape` | Saves your active review state, submits approvals, rejections, and comments back to the agent thread, and returns focus to the prompt box. |

### Code files and visual media

To organize workspace assets cleanly and keep text reviews focused on code and specifications, the picker separates files by format type:

* **Actionable code files**: Standard programming code, configuration files, and plan or report Markdown files that require explicit approvals (`approved`, `rejected`, or `pending`) and support granular line-level review comments.
* **Collapsible media drawer**: Visual asset files (such as PNG, JPG, JPEG, WebP, SVG, MP4, or WebM media) are grouped into a dedicated **Media** drawer header (`▸ Media (...)` when collapsed, `▾ Media (...)` when expanded) so binary or visual deliverables do not clutter code approval counts. Use the following actions to interact with media items:
* Highlight the **Media** header row and press `Enter` to expand or collapse the drawer list.
* Highlight a specific media item and press `Enter` to open the file inside your operating system’s native media viewer for full-resolution inspection.



---

## Viewing an artifact

To launch a close audit of a file’s code structure, diff, or proposed logic, select `open` (or press `Enter` with `open` focused on a highlighted code or document row) to open the **Artifact Detail Viewer**. The top status line shows the active file path along with scroll percentage, current cursor line (`L<line>`), visible line range (`start-end/total`), review status, active Mermaid mode, and zoom level.

```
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

### Auditing and navigation

Use the following keyboard shortcuts to navigate the detail viewer efficiently across long source files, unified diffs, and multi-section specifications:

* **Scrolling**: Scroll page-by-page with `PageUp`/`PageDown` for rapid traversal, or move line-by-line using `j`/`k` (or standard arrow keys) while keeping the active cursor highlight aligned with your inspection point.
* **Boundary jump**: Press `g` to jump immediately to the top of the file (line 1) to review headers, imports, or executive summaries, and press `Shift+G` to jump directly to the bottom line to inspect trailing exports, cleanup logic, or verification steps.
* **Toggle gutter**: Press `l` to toggle the line number gutter on and off for a cleaner presentation of raw code snippets, diff hunks, or wide Markdown tables without leading line numbers.

### Granular line commenting

When a specific function, condition, schema table, or rollout step needs adjustment, attach targeted notes directly to the relevant line number instead of leaving vague top-level feedback:

1. Navigate and position your cursor on the target line using `j`/`k` or `↑`/`↓`.
2. Press `c` to open an inline, multi-line text editor buffer attached directly to that line number (pre-filling any existing comment on that line so you can refine it).
3. Draft your descriptive feedback—such as missing error handling, retry or concurrency bounds, security checks, or test assertions—and press `Esc` to save and submit the comment (or `Ctrl+C` to cancel without saving). The line is updated with a visual comment indicator (`💬`) and renders your note directly beneath the line.
4. To delete your active feedback, position your cursor on the commented line and press `d` (or clear the buffer text and press `Esc`).

### Custom Mermaid diagram rendering

If the active document contains structured system flowcharts, sequence flows, database relationships, or architectural topologies, use the following controls to inspect diagrams in the format best suited to your terminal and task:

* **Cycle render modes (`m`)**: Press `m` to cycle through the following visual rendering modes, automatically cleaning up inline graphics (`a=d`) when leaving Kitty graphics mode:
* **ASCII box art** (default): Renders diagrams as clean, high-performance text art compatible with all shells, SSH sessions, and terminal multiplexers.
* **Kitty graphics image**: Renders diagrams natively as inline graphics within Kitty-compatible terminal emulators using chunked escape sequences positioned relative to the cursor.
* **Raw code**: Shows the raw Markdown code block fences (````mermaid`) so you can verify node IDs, edge labels, and diagram syntax directly.


* **Zooming graphics**: When Kitty graphics image mode is active, press `ctrl+=` to zoom in and scale up the diagram or cell geometry, and `ctrl+-` to zoom out for a more compact view.

Press `Esc` to close the detail viewer, clear any active inline graphics, and return to the primary picker checklist.
