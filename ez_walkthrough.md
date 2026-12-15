# Reviewing Artifacts: End-to-End Walkthrough

Auditing generated code, reviewing implementation proposals, attaching line-level feedback comments, and verifying visual media assets before applying edits to your local filesystem provides a structured, transparent engineering checkpoint between autonomous agent output and your working repository. By separating **inspection and decision-making** (`ReviewSessionState`, `ArtifactReviewController`, `FeedbackSynthesizer`, and `ThreadSubmissionFormatter`) from **physical disk mutation** (`SafeFilesystemApplier` and `diff_parser`), `ez_finisher` ensures that only verified, comment-resolved changes reach your workspace while rejected code and line-anchored notes feed directly back into the agent's next revision cycle.

---

## Collaboration and Co-Steering Across Multi-Step Workflows

An **artifact** is a coherent deliverable created by a coding agent during a task to communicate architectural trade-offs, implementation steps, diff hunks, topology diagrams, or visual evidence such as charts and screenshots. Rather than forcing you to reconstruct design intent from dozens of interleaved tool calls or scrolling terminal output, artifacts group related changes into reviewable units.

As autonomous agents tackle longer-horizon engineering tasks—such as scaling a telemetry ingestion service from 100 to 10,000 sensor nodes—artifacts support asynchronous co-steering:

* **Checkpoint inspection without micromanagement**: You let the agent draft plans, worker modules, and tests, then inspect the resulting deliverables at clear milestones.
* **Surgical course correction**: If a proposed module omits backpressure limits, misuses an async primitive, or proposes a risky rollout step, you reject that specific artifact or leave line-level feedback explaining exact constraints rather than discarding healthy work elsewhere.
* **Safe boundary before filesystem writes**: Decisions, inline comments, and revision prompts are recorded and serialized first, while `SafeFilesystemApplier` enforces approval gates, comment-hold rules, path containment, and atomic writes before touching target files.

The terminal UI partitions review work across two complementary views:

* **Artifact Picker Overlay (`/artifact`)**: A checklist menu showing review status markers (`[ ]`, `[✓ approved]`, `[✗ rejected]`), `new` file indicators, inline action buttons (`open`, `approve`, `reject`), quick 12-line previews (`p`), bulk actions (`Shift+A` / `Shift+R`), and a collapsible **Media** drawer.
* **Artifact Detail Viewer**: A full-screen inspection view with numbered lines (or toggleable line gutters via `l`), cursor tracking (`L<line>`), scroll percentages, inline multi-line comment editing (`c` and `d`), and multi-mode Mermaid diagram rendering (`m` across `ascii`, `kitty`, and `raw`) with zoom scaling (`ctrl+=` / `ctrl+-`).

---

## End-to-End Session Walkthrough (`session-alpha-centauri-v2`)

Suppose an agent has staged four artifacts in a workspace for the **Alpha-Centauri Telemetry Scaling Engine** upgrade:

1. `release_notes.md` (`PLAN_MARKDOWN`, `is_new_file=True`)
2. `implementation_plan.md` (`PLAN_MARKDOWN`, `is_new_file=True`, containing a `mermaid` architecture block)
3. `data_processor.py` (`CODE`, `is_new_file=False`, modifying batch ingestion)
4. `assets/architecture_topology.png` (`MEDIA`, `is_new_file=True`)

### Step 1: Open the Picker and Triage Actionable vs. Media Artifacts

When the status bar shows `4 artifacts · /artifact to review` (or `10 artifacts · /artifact to review` in a larger batch), you press `ctrl+r` to open the **Artifact Picker**.

```text
4 artifacts · /artifact to review
Action required (3 left)
› [ ] new release_notes.md           [open]  approve  reject
  [ ] new implementation_plan.md
  [ ] data_processor.py
  ▸ Media (1 assets)

```

* You press `p` on `release_notes.md` to expand a 12-line inline preview, confirm the release notes accurately summarize v2.0.0 async ingestion and dynamic config polling, and press `y` to mark it `[✓ approved]`.
* You highlight `▸ Media (1 assets)` and press `Enter` to expand it to `▾ Media (1 assets)`, then press `Enter` on `assets/architecture_topology.png` to inspect the diagram in your OS native viewer. Because media files are visual assets rather than text edits, they do not count against actionable code/plan approvals.

### Step 2: Audit `implementation_plan.md` and Attach a Line Comment

You move down (`j` / `↓`) to `implementation_plan.md`, ensure `[open]` is focused (`h` / `l`), and press `Enter` to enter the **Artifact Detail Viewer**.

* You press `m` to cycle the embedded Mermaid diagram from **ASCII box art** to **Kitty graphics image** (or **Raw code**), and use `ctrl+=` / `ctrl+-` to scale zoom (`50%`–`250%`).
* Scrolling down to line 4 (`"and verification procedures."` / rollout verification section), you press `c` to open the inline multi-line comment buffer on line 4 and enter:
> `Add explicit canary rollback thresholds and queue-depth recovery checks before cutover.`


* Pressing `Esc` saves the comment (`💬` appears on line 4). You also mark `implementation_plan.md` as `approved` in the picker—because it still has a line-level comment attached, `SafeFilesystemApplier` treats it as a **comment-hold** by default (`SKIPPED_HAS_COMMENTS`) unless `--allow-commented` is explicitly passed.

### Step 3: Inspect and Reject `data_processor.py` with Line Feedback

You open `data_processor.py` in the detail viewer, navigate to line 3 (`async def ingest_batch(records: list[dict]) -> int:`), press `c`, and add:

> `Enforce a semaphore/concurrency cap and explicit batch-size validation so bursts > 10,000 records/s apply backpressure.`

* After pressing `Esc` to save the comment and `Esc` to return to the picker, you press `n` on `data_processor.py` to mark it `[✗ rejected]`.

### Step 4: Submit on `Esc`, Synthesize the Revision Prompt, and Apply Approved Edits

Pressing `Esc` in the **Artifact Picker** emits any pending Kitty cleanup sequence (`a=d`), optionally saves a resumable session snapshot (`--save-session`), and builds the structured `ThreadSubmissionPayload` (`event_type = "artifact_review_submitted"`).

From that review state:

* **Approved & comment-free (`release_notes.md`)**: Eligible for immediate atomic application by `SafeFilesystemApplier` (`resolve_safe_workspace_path` checks path containment and symlinks, then writes via temporary file + `os.fsync` + `os.replace`).
* **Approved with comment (`implementation_plan.md`)**: Held back by default (`SKIPPED_HAS_COMMENTS`) so your note on line 4 is addressed first, while still appearing in `commented_paths`.
* **Rejected (`data_processor.py`)**: Never written to disk (`SKIPPED_UNAPPROVED`) and included under `## Rejected Artifacts Requiring Rework` in `FeedbackSynthesizer.synthesize(state)` along with the line-3 snippet and comment.

---

## Reference Summary: Keybindings, Modes, and Controls

| Context | Key / Control | Behavior |
| --- | --- | --- |
| **Picker** | `↑` / `↓` or `j` / `k` | Move selection across actionable artifacts and **Media** drawer rows. |
| **Picker** | `h` / `l` or `←` / `→` | Switch focus among `open`, `approve`, and `reject` row actions. |
| **Picker** | `p` | Toggle 12-line inline preview under the selected artifact. |
| **Picker** | `y` / `n` | Approve (`✓ approved`) or reject (`✗ rejected`) the selected artifact. |
| **Picker** | `Shift+A` / `Shift+R` | Bulk-approve or bulk-reject all pending actionable artifacts. |
| **Picker** | `Enter` | Run focused action (`open`, `approve`, `reject`), toggle **Media** drawer, or open media file. |
| **Picker** | `Esc` | Clean up Kitty graphics, save snapshot (if configured), emit thread submission payload, and exit picker. |
| **Detail Viewer** | `j` / `k` / `↑` / `↓`, `PageUp` / `PageDown`, `g` / `Shift+G` | Line scroll, page scroll, and jump to top (`g`) or bottom (`Shift+G`). |
| **Detail Viewer** | `l` | Toggle line-number gutter visibility. |
| **Detail Viewer** | `c` / `d` | Open inline comment editor on `cursor_line` (`Esc` saves, `Ctrl+C` cancels) or delete comment on `cursor_line` (`d`). |
| **Detail Viewer** | `m` / `ctrl+=` / `ctrl+-` | Cycle Mermaid mode (`ascii` -> `kitty` -> `raw`) and adjust zoom (`50%`–`250%`). |
| **Detail Viewer** | `Esc` | Emit Kitty delete (`a=d`) for active diagram image ID and return to the picker. |

---

## End-to-End `/artifact` Review Session Walkthrough

Below is a complete walkthrough of a review session for the **Alpha-Centauri Telemetry Scaling Engine** (`session-alpha-centauri-v2`), moving from initial artifact inspection through approvals, rejections, line-level comments, revision prompt synthesis, thread submission on `Esc`, and safe filesystem application.

---

### 1. Open `/artifact` and Triage the Checklist

Press `ctrl+r` from the prompt box to open the **Artifact Picker** overlay (`UIMode.PICKER`). The session contains four artifacts:

* `new release_notes.md` (`PLAN_MARKDOWN`) — status: `pending`
* `new implementation_plan.md` (`PLAN_MARKDOWN`) — status: `pending`
* `data_processor.py` (`CODE`) — status: `pending`
* `▸ Media (1 assets)` (`assets/architecture_topology.png`) — collapsed media drawer

Quick triage actions in the picker:

1. Highlight `release_notes.md` (`j`/`k` or `↑`/`↓`), press `p` to toggle the 12-line inline preview, verify the changelog entries, and press `y` to mark it **`approved`**.
2. Highlight `▸ Media (1 assets)` and press `Enter` to expand the drawer (`▾ Media (1 assets)`), then press `Enter` on `assets/architecture_topology.png` to open it in your OS native viewer.

---

### 2. Inspect in Detail Viewer, Attach Line Comments, and Reject Risky Edits

Move focus to `open` (`h`/`l` or `←`/`→`) and press `Enter` to enter **Detail Viewer Mode** (`UIMode.DETAIL`):

1. **Audit `implementation_plan.md**`:
* Press `m` to cycle Mermaid rendering from `ascii` to `kitty` (positioned relative to the active cursor row and column, scaled with `ctrl+=` / `ctrl+-`).
* Scroll to line 4 (`j`/`↓`), press `c` to open `CommentEditorSession`, enter `"Include explicit canary rollback criteria before switching traffic to the message queue."`, and press `Esc` to save (`💬` badge appears on line 4).
* Press `Esc` to exit the detail viewer, emitting the Kitty delete sequence (`a=d,d=i,i=42`) and returning to the picker. Mark `implementation_plan.md` as **`approved`** (`y`)—because it has a line comment attached, `SafeFilesystemApplier` will hold it back by default until the note is addressed (`comment-hold`).


2. **Audit `data_processor.py**`:
* Open `data_processor.py` in the detail viewer, move to line 3 (`async def ingest_batch(...)`), press `c`, add `"Bound concurrent batch workers with a Semaphore and enforce max batch size of 500."`, and press `Esc` to save.
* Return to the picker (`Esc`) and press `n` to mark `data_processor.py` as **`rejected`**.



---

### 3. Submit via `Esc` and Synthesize the Revision Prompt

Pressing `Esc` in the picker cleans up any active Kitty graphics, saves the session snapshot if configured, and packages the review into a structured submission payload via `ThreadSubmissionFormatter`:

```json
{
  "event_type": "artifact_review_submitted",
  "schema_version": 1,
  "session_id": "session-alpha-centauri-v2",
  "summary": {
    "total_items": 4,
    "actionable_items": 3,
    "media_items": 1,
    "approved_count": 2,
    "rejected_count": 1,
    "pending_count": 0,
    "comment_hold_count": 1,
    "total_comments": 2
  },
  "approved_paths": ["release_notes.md", "implementation_plan.md"],
  "rejected_paths": ["data_processor.py"],
  "media_paths": ["assets/architecture_topology.png"]
}

```

Next, `FeedbackSynthesizer().synthesize(state)` generates a structured revision prompt for the coding agent:

* **Approved without blocking comments (`release_notes.md`)**: Marked to preserve without regression.
* **Rejected (`data_processor.py`)**: Grouped under **Rejected Artifacts Requiring Rework**, including the line-3 code snippet (`>    3 | async def ingest_batch(...)`) and the comment on concurrency bounds and batch size.
* **Approved with comment (`implementation_plan.md`)**: Grouped under **Line-Level Comments on Non-Rejected Artifacts** with line-4 context so the agent adds canary rollback criteria before the file is applied.

---

### 4. Apply Approved, Comment-Free Edits Safely

Running `SafeFilesystemApplier(workspace_root=..., allow_commented=False).apply_session(state)` (or `ez-finisher --apply`) enforces all safety gates:

| Artifact | Status & Comments | Applier Outcome | Reason |
| --- | --- | --- | --- |
| `release_notes.md` | `approved`, 0 comments | `applied` | Passed path/symlink checks and written atomically via temp file + `os.replace`. |
| `implementation_plan.md` | `approved`, 1 comment | `skipped_has_comments` | Held back because line 4 still has an unresolved review comment (`allow_commented=False`). |
| `data_processor.py` | `rejected`, 1 comment | `skipped_unapproved` | Rejected edit is not written to disk; routed to the agent revision prompt instead. |
| `assets/architecture_topology.png` | `media` | `skipped_media` | Visual media asset is excluded from text diff/file application. |

After the coding agent updates `data_processor.py` and `implementation_plan.md` and you resolve the comments and approve both files in a follow-up `/artifact` pass, re-running `SafeFilesystemApplier` applies the remaining approved changes atomically with rollback protection if any write fails.