## Customizing `config/default_keybindings.toml`

You can customize keyboard shortcuts in `config/default_keybindings.toml` (or place a project/user override file and pass `--keybindings-config`) without modifying `InteractiveReviewApp`.

### Example 1: Ergonomic Single-Handed & Preview-First Profile

Use this configuration when you prefer `a` for quick approval, `x` for rejection, `space` for toggling 12-line inline previews, and uppercase `M` for cycling Mermaid render modes.

```toml
[meta]
profile = "preview_first_ergo"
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
page_up = ["pageup"]
page_down = ["pagedown"]
jump_top = ["g"]
jump_bottom = ["shift+g"]
toggle_gutter = ["l"]
add_comment = ["c"]
delete_comment = ["d"]
cycle_mermaid_mode = ["shift+m", "m"]
zoom_in = ["ctrl+="]
zoom_out = ["ctrl+-"]
close_viewer = ["escape"]

```

### Example 2: Arrow-Key & Explicit Confirmation Profile

Use this layout for teammates who prefer arrow keys and function-style shortcuts rather than `h`/`j`/`k`/`l` navigation.

```toml
[meta]
profile = "arrows_and_explicit"
status_bar_hint = "/artifact to review"
quick_open_shortcut = "ctrl+r"

[picker]
scroll_up = ["up"]
scroll_down = ["down"]
switch_button_left = ["left"]
switch_button_right = ["right"]
toggle_preview = ["p"]
approve_item = ["y"]
reject_item = ["n"]
approve_all = ["shift+a"]
reject_all = ["shift+r"]
confirm_action = ["enter"]
close_and_submit = ["escape"]

[detail_viewer]
scroll_up = ["up"]
scroll_down = ["down"]
page_up = ["pageup"]
page_down = ["pagedown"]
jump_top = ["pageup"]
jump_bottom = ["pagedown"]
toggle_gutter = ["l"]
add_comment = ["c"]
delete_comment = ["d"]
cycle_mermaid_mode = ["m"]
zoom_in = ["ctrl+="]
zoom_out = ["ctrl+-"]
close_viewer = ["escape"]

```

Validate your changes before starting the TUI using:

```bash
ez-finisher --check-keybindings
ez-finisher --check-keybindings --keybindings-config path/to/custom_keybindings.toml

```

---

## Configuring Session Retention Policies for Long-Running Projects

For long-running repositories where `/artifact` checkpoints accumulate across feature branches, sprints, or autonomous coding runs, `RetentionPolicy` and `prune_session_snapshots(...)` in `src/ez_finisher/session_retention.py` keep `.ez_finisher/sessions` tidy while protecting unfinished reviews.

### Policy Parameters

* **`max_keep_sessions`**: Maximum number of newest snapshots to retain (for example, `25` for active multi-week work or `10` for tight local storage).
* **`max_age_days`**: Age threshold in days based on the snapshot's `saved_at` timestamp (for example, `14` days; set to `None` to disable age-based pruning).
* **`prune_completed_only`**: When `True`, only sessions with zero pending actionable artifacts (`pending_actionable_count == 0`) are eligible for pruning, ensuring in-progress reviews are never deleted automatically.
* **`dry_run`**: When `True`, computes `pruned_records` and `freed_bytes` without removing files from disk.

### Example Retention Configurations

```python
from datetime import datetime, timezone
from pathlib import Path

from ez_finisher.session_retention import RetentionPolicy, prune_session_snapshots
from ez_finisher.session_store import default_session_store_dir


def run_long_running_cleanup(workspace_root: Path, dry_run: bool = True) -> None:
    store_dir = default_session_store_dir(workspace_root)

    # Conservative policy for active multi-week engineering milestones:
    # keep up to 30 snapshots, expire completed sessions older than 21 days,
    # and never prune sessions that still have pending items.
    policy = RetentionPolicy(
        max_keep_sessions=30,
        max_age_days=21,
        prune_completed_only=True,
        dry_run=dry_run,
    )

    report = prune_session_snapshots(
        store_dir=store_dir,
        policy=policy,
        now=datetime.now(timezone.utc),
    )

    print(
        f"Dry-run={report.dry_run} | Kept={len(report.kept_paths)} | "
        f"Pruned={report.pruned_count} | Freed={report.freed_bytes} bytes"
    )
    for record in report.pruned_records:
        print(f"  - {record.session_id} ({record.path.name}): {record.reason}")

```

For stricter disk limits (such as ephemeral CI runners or large staged artifact snapshots), lower `max_keep_sessions` (for example, `10`) and `max_age_days` (for example, `7`), and run with `dry_run=True` first to inspect `report.pruned_records` before enabling live deletion (`dry_run=False`).