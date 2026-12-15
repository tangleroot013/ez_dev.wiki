## Keybindings Validation & Diagnostics (`--check-keybindings`)

Providing a dedicated `--check-keybindings` diagnostic command in `ez-finisher` lets users and Continuous Integration (CI) checks verify that `config/default_keybindings.toml` (plus any custom override file passed via `--keybindings-config`) parses cleanly, avoids unknown action names or duplicate shortcut collisions within the same UI mode, and maps every key token to a valid `prompt_toolkit` key binding before launching the interactive `/artifact` TUI.

### Validation Rules Checked

1. **TOML Syntax & Schema Integrity**: Verifies that the configuration file exists (when explicitly requested) and parses cleanly with `tomllib` / `tomli`, reporting exact line/column TOML syntax errors with a non-zero exit code (`exit 2`).
2. **Unknown Action Detection**: Flags unrecognized keys inside `[meta]`, `[picker]`, or `[detail_viewer]` so typos (for example, `aprove_item` instead of `approve_item`) surface immediately as warnings rather than failing silently.
3. **Intra-Mode Shortcut Collision Detection**: Checks whether two distinct actions in `[picker]` or two distinct actions in `[detail_viewer]` claim the exact same normalized key sequence (for example, binding `y` to both `approve_item` and `toggle_preview`), reporting exact conflicting action pairs.
4. **Empty Binding Guard**: Ensures no required action resolves to an empty key list (`[]`), preventing unreachable commands such as `close_and_submit` or `close_viewer`.
5. **Structured Summary Table**: Prints the active profile name, resolved file source paths, status bar hints, and a formatted breakdown of all `[picker]` and `[detail_viewer]` actions and their normalized `prompt_toolkit` key sequences.

---

## Keybindings Validator Module (`src/ez_finisher/ui/keybindings.py`)

Extend `src/ez_finisher/ui/keybindings.py` with `KeybindingValidationReport` and `validate_keybindings_file(...)` so both the CLI and automated tests can inspect warnings, errors, and resolved shortcut tables programmatically.

```python
from __future__ import annotations

from dataclasses import dataclass, field
from pathlib import Path
from typing import Any

try:
    import tomllib  # type: ignore[attr-defined]
except ModuleNotFoundError:  # pragma: no cover - Python < 3.11 fallback
    import tomli as tomllib  # type: ignore[no-redef]


DEFAULT_PICKER_BINDINGS: dict[str, list[str]] = {
    "scroll_up": ["up", "k"],
    "scroll_down": ["down", "j"],
    "switch_button_left": ["left", "h"],
    "switch_button_right": ["right", "l"],
    "toggle_preview": ["p"],
    "approve_item": ["y"],
    "reject_item": ["n"],
    "approve_all": ["A"],
    "reject_all": ["R"],
    "confirm_action": ["enter"],
    "close_and_submit": ["escape"],
}

DEFAULT_DETAIL_BINDINGS: dict[str, list[str]] = {
    "scroll_up": ["up", "k"],
    "scroll_down": ["down", "j"],
    "page_up": ["pageup"],
    "page_down": ["pagedown"],
    "jump_top": ["g"],
    "jump_bottom": ["G"],
    "toggle_gutter": ["l"],
    "add_comment": ["c"],
    "delete_comment": ["d"],
    "cycle_mermaid_mode": ["m"],
    "zoom_in": ["c-="],
    "zoom_out": ["c--"],
    "close_viewer": ["escape"],
}

ALLOWED_META_KEYS = {"profile", "status_bar_hint", "quick_open_shortcut"}
ALLOWED_SECTIONS = {"meta", "picker", "detail_viewer"}

_SPECIAL_KEY_MAP: dict[str, str] = {
    "esc": "escape",
    "escape": "escape",
    "return": "enter",
    "enter": "enter",
    "pgup": "pageup",
    "page_up": "pageup",
    "pageup": "pageup",
    "pgdn": "pagedown",
    "page_down": "pagedown",
    "pagedown": "pagedown",
    "shift+a": "A",
    "shift+r": "R",
    "shift+g": "G",
    "ctrl+=": "c-=",
    "control+=": "c-=",
    "c-=": "c-=",
    "ctrl+-": "c--",
    "control+-": "c--",
    "c--": "c--",
    "ctrl+c": "c-c",
    "c-c": "c-c",
}


def normalize_key_token(raw_key: str) -> str:
    """Normalize a TOML keybinding label into a `prompt_toolkit` key sequence token."""
    cleaned = raw_key.strip()
    if not cleaned:
        return ""
    lowered = cleaned.lower()
    if lowered in _SPECIAL_KEY_MAP:
        return _SPECIAL_KEY_MAP[lowered]
    if lowered.startswith("shift+") and len(cleaned) == 7:
        return cleaned[-1].upper()
    if lowered.startswith("ctrl+") and len(cleaned) == 6:
        return f"c-{cleaned[-1].lower()}"
    return cleaned


def _normalize_binding_group(
    raw_section: Any,
    defaults: dict[str, list[str]],
) -> dict[str, list[str]]:
    """Merge a parsed TOML section into `defaults` while normalizing key tokens."""
    merged: dict[str, list[str]] = {action: list(keys) for action, keys in defaults.items()}
    if not isinstance(raw_section, dict):
        return merged

    for action_name, raw_keys in raw_section.items():
        if action_name not in merged:
            continue
        if isinstance(raw_keys, str):
            candidate_list = [raw_keys]
        elif isinstance(raw_keys, list):
            candidate_list = [str(item) for item in raw_keys if isinstance(item, (str, int, float))]
        else:
            continue

        normalized_keys: list[str] = []
        for token in candidate_list:
            norm = normalize_key_token(token)
            if norm and norm not in normalized_keys:
                normalized_keys.append(norm)

        if normalized_keys:
            merged[action_name] = normalized_keys

    return merged


@dataclass
class KeybindingConfig:
    """Resolved keybinding configuration for the picker and detail viewer modes."""

    profile: str = "default_vim_friendly"
    status_bar_hint: str = "/artifact to review"
    quick_open_shortcut: str = "c-r"
    picker: dict[str, list[str]] = field(
        default_factory=lambda: {k: list(v) for k, v in DEFAULT_PICKER_BINDINGS.items()}
    )
    detail_viewer: dict[str, list[str]] = field(
        default_factory=lambda: {k: list(v) for k, v in DEFAULT_DETAIL_BINDINGS.items()}
    )
    source_paths: list[Path] = field(default_factory=list)

    def keys_for_picker(self, action: str) -> list[str]:
        return list(self.picker.get(action, DEFAULT_PICKER_BINDINGS.get(action, [])))

    def keys_for_detail(self, action: str) -> list[str]:
        return list(self.detail_viewer.get(action, DEFAULT_DETAIL_BINDINGS.get(action, [])))

    def primary_hint(self, section: str, action: str, fallback: str = "") -> str:
        group = self.picker if section == "picker" else self.detail_viewer
        keys = group.get(action) or []
        return keys[0] if keys else fallback


@dataclass
class KeybindingValidationReport:
    """Validation diagnostics and resolved keybindings produced by `--check-keybindings`."""

    config: KeybindingConfig
    errors: list[str] = field(default_factory=list)
    warnings: list[str] = field(default_factory=list)

    @property
    def is_valid(self) -> bool:
        return len(self.errors) == 0

    def format_summary(self) -> str:
        """Render a human-readable diagnostics and shortcut table for terminal output."""
        lines: list[str] = [
            f"Keybinding Profile : {self.config.profile}",
            f"Status Bar Hint    : {self.config.status_bar_hint}",
            f"Quick-Open Shortcut: {self.config.quick_open_shortcut}",
            "Loaded Sources     : "
            + (
                ", ".join(str(p) for p in self.config.source_paths)
                if self.config.source_paths
                else "(built-in defaults only)"
            ),
            "",
            "[picker] Resolved Shortcuts:",
        ]
        for action, keys in self.config.picker.items():
            lines.append(f"  {action:<22} -> {', '.join(keys)}")

        lines.extend(["", "[detail_viewer] Resolved Shortcuts:"])
        for action, keys in self.config.detail_viewer.items():
            lines.append(f"  {action:<22} -> {', '.join(keys)}")

        if self.warnings:
            lines.extend(["", "Warnings:"])
            for warn in self.warnings:
                lines.append(f"  - [WARN] {warn}")

        if self.errors:
            lines.extend(["", "Validation Errors:"])
            for err in self.errors:
                lines.append(f"  - [ERROR] {err}")
        else:
            lines.extend(["", "Validation Result: OK (no schema errors or shortcut collisions)"])

        return "\n".join(lines)


def discover_default_keybinding_path(workspace_root: Path | None = None) -> Path | None:
    """Locate `config/default_keybindings.toml` relative to the package or workspace."""
    candidates: list[Path] = []
    here = Path(__file__).resolve()
    for parent in here.parents:
        candidates.append(parent / "config" / "default_keybindings.toml")
    if workspace_root is not None:
        candidates.append(workspace_root.resolve() / "config" / "default_keybindings.toml")

    for candidate in candidates:
        if candidate.is_file():
            return candidate
    return None


def load_keybindings_config(
    config_path: Path | None = None,
    override_path: Path | None = None,
    workspace_root: Path | None = None,
) -> KeybindingConfig:
    """Load keybindings from `config/default_keybindings.toml` and optional override files."""
    resolved_default = (
        config_path.resolve() if config_path is not None else discover_default_keybinding_path(workspace_root)
    )
    loaded_sources: list[Path] = []

    profile = "default_vim_friendly"
    status_bar_hint = "/artifact to review"
    quick_open_shortcut = "c-r"
    picker_map = {k: list(v) for k, v in DEFAULT_PICKER_BINDINGS.items()}
    detail_map = {k: list(v) for k, v in DEFAULT_DETAIL_BINDINGS.items()}

    for file_path in [resolved_default, override_path.resolve() if override_path is not None else None]:
        if file_path is None or not file_path.exists() or not file_path.is_file():
            continue
        raw_text = file_path.read_text(encoding="utf-8")
        data = tomllib.loads(raw_text)
        if not isinstance(data, dict):
            continue

        loaded_sources.append(file_path)
        meta = data.get("meta")
        if isinstance(meta, dict):
            if isinstance(meta.get("profile"), str) and meta["profile"].strip():
                profile = meta["profile"].strip()
            if isinstance(meta.get("status_bar_hint"), str) and meta["status_bar_hint"].strip():
                status_bar_hint = meta["status_bar_hint"].strip()
            if isinstance(meta.get("quick_open_shortcut"), str) and meta["quick_open_shortcut"].strip():
                quick_open_shortcut = normalize_key_token(meta["quick_open_shortcut"])

        picker_map = _normalize_binding_group(data.get("picker"), picker_map)
        detail_map = _normalize_binding_group(data.get("detail_viewer"), detail_map)

    return KeybindingConfig(
        profile=profile,
        status_bar_hint=status_bar_hint,
        quick_open_shortcut=quick_open_shortcut,
        picker=picker_map,
        detail_viewer=detail_map,
        source_paths=loaded_sources,
    )


def _check_group_collisions(
    section_name: str,
    bindings: dict[str, list[str]],
    errors: list[str],
) -> None:
    """Detect empty action bindings or duplicate key sequences within a single UI mode."""
    seen_keys: dict[str, str] = {}
    for action, keys in bindings.items():
        if not keys:
            errors.append(f"[{section_name}] action '{action}' has no valid key bindings.")
            continue
        for key in keys:
            existing_action = seen_keys.get(key)
            if existing_action is not None and existing_action != action:
                errors.append(
                    f"[{section_name}] duplicate key '{key}' bound to both '{existing_action}' and '{action}'."
                )
            else:
                seen_keys[key] = action


def validate_keybindings_file(
    config_path: Path | None = None,
    override_path: Path | None = None,
    workspace_root: Path | None = None,
) -> KeybindingValidationReport:
    """Validate keybinding TOML files and return structured errors, warnings, and resolved shortcuts."""
    errors: list[str] = []
    warnings: list[str] = []

    target_default = (
        config_path.resolve() if config_path is not None else discover_default_keybinding_path(workspace_root)
    )
    if config_path is not None and (target_default is None or not target_default.is_file()):
        errors.append(f"Explicit keybindings config file not found: {config_path}")

    if override_path is not None and not override_path.resolve().is_file():
        errors.append(f"Override keybindings config file not found: {override_path}")

    files_to_inspect: list[Path] = []
    if target_default is not None and target_default.is_file():
        files_to_inspect.append(target_default)
    if override_path is not None and override_path.resolve().is_file():
        files_to_inspect.append(override_path.resolve())

    for inspect_path in files_to_inspect:
        try:
            parsed = tomllib.loads(inspect_path.read_text(encoding="utf-8"))
        except Exception as exc:
            errors.append(f"Failed parsing TOML in {inspect_path}: {exc}")
            continue

        if not isinstance(parsed, dict):
            errors.append(f"Root TOML document in {inspect_path} must be a table.")
            continue

        for section_key in parsed:
            if section_key not in ALLOWED_SECTIONS:
                warnings.append(f"{inspect_path.name}: unknown top-level section '[{section_key}]'.")

        meta_sec = parsed.get("meta")
        if isinstance(meta_sec, dict):
            for k in meta_sec:
                if k not in ALLOWED_META_KEYS:
                    warnings.append(f"{inspect_path.name}: unknown [meta] key '{k}'.")
        elif meta_sec is not None:
            errors.append(f"{inspect_path.name}: [meta] must be a TOML table.")

        for sec_name, known_actions in (
            ("picker", DEFAULT_PICKER_BINDINGS),
            ("detail_viewer", DEFAULT_DETAIL_BINDINGS),
        ):
            sec_val = parsed.get(sec_name)
            if sec_val is None:
                continue
            if not isinstance(sec_val, dict):
                errors.append(f"{inspect_path.name}: [{sec_name}] must be a TOML table.")
                continue
            for action_name, raw_keys in sec_val.items():
                if action_name not in known_actions:
                    warnings.append(f"{inspect_path.name}: unknown action '{action_name}' in [{sec_name}].")
                    continue
                if isinstance(raw_keys, list) and len(raw_keys) == 0:
                    errors.append(f"{inspect_path.name}: [{sec_name}].{action_name} cannot be an empty list.")
                elif not isinstance(raw_keys, (str, list)):
                    errors.append(
                        f"{inspect_path.name}: [{sec_name}].{action_name} must be a string or list of strings."
                    )

    if errors:
        fallback_cfg = KeybindingConfig(source_paths=files_to_inspect)
        return KeybindingValidationReport(config=fallback_cfg, errors=errors, warnings=warnings)

    resolved_cfg = load_keybindings_config(
        config_path=target_default,
        override_path=override_path,
        workspace_root=workspace_root,
    )
    _check_group_collisions("picker", resolved_cfg.picker, errors)
    _check_group_collisions("detail_viewer", resolved_cfg.detail_viewer, errors)

    return KeybindingValidationReport(config=resolved_cfg, errors=errors, warnings=warnings)

```

---

## CLI Integration (`src/ez_finisher/cli.py`)

Wire `--check-keybindings` and `--keybindings-config` into `src/ez_finisher/cli.py` so running `ez-finisher --check-keybindings` prints the full resolved shortcut table and exits with code `0` on valid configurations or `2` when schema or collision errors are detected.

```python
from __future__ import annotations

import argparse
import sys
from pathlib import Path

from .applier import SafeFilesystemApplier
from .feedback_synthesizer import FeedbackSynthesizer
from .models import ArtifactItem, ArtifactKind, ReviewSessionState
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

kb_config = load_keybindings_config(
    override_path=args.keybindings_config,
    workspace_root=resolved_workspace,
)

state = (
    load_workspace_artifacts(resolved_workspace, staged_dir=args.staged)
    if args.staged is not None
    else build_default_session(resolved_workspace)
)

store_dir = default_session_store_dir(resolved_workspace)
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

## Validation & CLI Unit Tests (`tests/test_keybindings.py`)

```python
import subprocess
import sys
from pathlib import Path

from ez_finisher.ui.keybindings import validate_keybindings_file


def test_validate_default_keybindings_succeeds() -> None:
    report = validate_keybindings_file()
    assert report.is_valid is True
    assert report.errors == []
    summary = report.format_summary()
    assert "[picker] Resolved Shortcuts:" in summary
    assert "[detail_viewer] Resolved Shortcuts:" in summary
    assert "approve_all" in summary
    assert "cycle_mermaid_mode" in summary


def test_validate_detects_duplicate_key_collision(tmp_path: Path) -> None:
    bad_toml = tmp_path / "collision.toml"
    bad_toml.write_text(
        """
[picker]
approve_item = ["y"]
reject_item = ["y"]
""",
        encoding="utf-8",
    )
    report = validate_keybindings_file(config_path=bad_toml)
    assert report.is_valid is False
    assert any("duplicate key 'y'" in err for err in report.errors)


def test_cli_check_keybindings_exit_codes(tmp_path: Path) -> None:
    ok_proc = subprocess.run(
        [sys.executable, "-m", "ez_finisher.cli", "--check-keybindings"],
        capture_output=True,
        text=True,
        check=False,
    )
    assert ok_proc.returncode == 0
    assert "Validation Result: OK" in ok_proc.stdout

    invalid_file = tmp_path / "broken.toml"
    invalid_file.write_text("[picker\nbroken_toml = ", encoding="utf-8")
    err_proc = subprocess.run(
        [
            sys.executable,
            "-m",
            "ez_finisher.cli",
            "--check-keybindings",
            "--keybindings-config",
            str(invalid_file),
        ],
        capture_output=True,
        text=True,
        check=False,
    )
    assert err_proc.returncode == 2
    assert "Validation Errors:" in err_proc.stdout

```

To validate `config/default_keybindings.toml` (and any user overrides) directly from the command line without launching the full-screen TUI, add a validation helper in `src/ez_finisher/ui/keybindings.py` and wire `--check-keybindings` into `src/ez_finisher/cli.py`.

---

### 1. Keybindings Validator & Formatter (`src/ez_finisher/ui/keybindings.py`)

Add `validate_keybindings_config` and `format_keybindings_report` to detect duplicate key assignments within the same mode (`picker` or `detail_viewer`), empty action bindings, or invalid TOML syntax, and format a clear summary table.

```python
from __future__ import annotations

from dataclasses import dataclass, field
from pathlib import Path
from typing import Any

try:
    import tomllib  # type: ignore[attr-defined]
except ModuleNotFoundError:  # pragma: no cover - Python < 3.11 fallback
    import tomli as tomllib  # type: ignore[no-redef]

from .keybindings import (
    DEFAULT_DETAIL_BINDINGS,
    DEFAULT_PICKER_BINDINGS,
    KeybindingConfig,
    discover_default_keybinding_path,
    load_keybindings_config,
)


@dataclass(frozen=True)
class KeybindingValidationResult:
    """Outcome of validating TOML keybinding files and resolved shortcut mappings."""

    is_valid: bool
    config: KeybindingConfig
    errors: list[str] = field(default_factory=list)
    warnings: list[str] = field(default_factory=list)


def validate_keybindings_config(
    config_path: Path | None = None,
    override_path: Path | None = None,
    workspace_root: Path | None = None,
) -> KeybindingValidationResult:
    """Validate TOML syntax, required actions, and intra-mode key collisions."""
    errors: list[str] = []
    warnings: list[str] = []

    resolved_default = (
        config_path.resolve()
        if config_path is not None
        else discover_default_keybinding_path(workspace_root)
    )
    if config_path is not None and not resolved_default.is_file():
        errors.append(f"Specified keybindings file not found: {resolved_default}")

    if override_path is not None and not override_path.resolve().is_file():
        errors.append(f"Specified override keybindings file not found: {override_path.resolve()}")

    # Check raw TOML parse errors and unknown section keys before loading merged config
    for target in [resolved_default, override_path.resolve() if override_path is not None else None]:
        if target is None or not target.is_file():
            continue
        try:
            raw_data: Any = tomllib.loads(target.read_text(encoding="utf-8"))
        except Exception as exc:
            errors.append(f"TOML syntax error in {target}: {exc}")
            continue

        if not isinstance(raw_data, dict):
            errors.append(f"Root TOML document must be a table in {target}")
            continue

        for section_name, known_actions in (
            ("picker", DEFAULT_PICKER_BINDINGS),
            ("detail_viewer", DEFAULT_DETAIL_BINDINGS),
        ):
            section = raw_data.get(section_name)
            if isinstance(section, dict):
                for action_key in section:
                    if action_key not in known_actions:
                        warnings.append(f"Unknown action '{section_name}.{action_key}' in {target.name}")

    cfg = load_keybindings_config(
        config_path=resolved_default if resolved_default and resolved_default.is_file() else None,
        override_path=override_path if override_path and override_path.is_file() else None,
        workspace_root=workspace_root,
    )

    # Detect duplicate keybindings within the same UI mode
    for mode_name, mapping in (("picker", cfg.picker), ("detail_viewer", cfg.detail_viewer)):
        seen_keys: dict[str, str] = {}
        for action, keys in mapping.items():
            if not keys:
                errors.append(f"Action '{mode_name}.{action}' has no bound keys.")
            for key_token in keys:
                if key_token in seen_keys:
                    errors.append(
                        f"Duplicate key '{key_token}' in [{mode_name}] bound to both "
                        f"'{seen_keys[key_token]}' and '{action}'."
                    )
                else:
                    seen_keys[key_token] = action

    return KeybindingValidationResult(
        is_valid=len(errors) == 0,
        config=cfg,
        errors=errors,
        warnings=warnings,
    )


def format_keybindings_report(result: KeybindingValidationResult) -> str:
    """Format a human-readable validation report and resolved shortcut table."""
    cfg = result.config
    sources = ", ".join(str(p) for p in cfg.source_paths) if cfg.source_paths else "(built-in defaults)"
    status_label = "VALID" if result.is_valid else "INVALID"

    lines: list[str] = [
        f"Keybindings Validation: {status_label}",
        f"Profile: {cfg.profile} | Quick open: {cfg.quick_open_shortcut} | Hint: {cfg.status_bar_hint}",
        f"Loaded sources: {sources}",
        "",
        "[picker]",
    ]
    for action, keys in cfg.picker.items():
        lines.append(f"  {action:<22} -> {', '.join(keys)}")

    lines.extend(["", "[detail_viewer]"])
    for action, keys in cfg.detail_viewer.items():
        lines.append(f"  {action:<22} -> {', '.join(keys)}")

    if result.warnings:
        lines.extend(["", "Warnings:"])
        for warn in result.warnings:
            lines.append(f"  - {warn}")

    if result.errors:
        lines.extend(["", "Errors:"])
        for err in result.errors:
            lines.append(f"  - {err}")

    return "\n".join(lines)

```

---

### 2. CLI Flag Integration (`src/ez_finisher/cli.py`)

Add `--check-keybindings` and `--keybindings` to `main()` so running `ez-finisher --check-keybindings` validates `config/default_keybindings.toml`, prints the resolved `[picker]` and `[detail_viewer]` shortcuts, and exits with status code `0` on success or `1` if validation errors are detected.

```python
from __future__ import annotations

import argparse
import sys
from pathlib import Path

from .applier import SafeFilesystemApplier
from .feedback_synthesizer import FeedbackSynthesizer
from .models import ArtifactItem, ArtifactKind, ReviewSessionState
from .session_store import (
    default_session_store_dir,
    load_latest_session,
    load_session_state,
    merge_resumed_decisions,
    save_session_state,
)
from .state import ArtifactReviewController
from .ui.app_loop import InteractiveReviewApp
from .ui.keybindings import (
    format_keybindings_report,
    load_keybindings_config,
    validate_keybindings_config,
)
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
parser.add_argument("--keybindings", type=Path, default=None, help="Optional custom keybindings TOML file")
parser.add_argument(
"--check-keybindings",
action="store_true",
help="Validate config/default_keybindings.toml and print resolved picker and detail viewer shortcuts",
)
parser.add_argument("--export", type=Path, default=None, help="Optional path to write JSON review decisions")
parser.add_argument("--revision-prompt", type=Path, default=None, help="Optional path to write revision prompt")
parser.add_argument("--save-session", type=Path, default=None, help="Optional path to save session snapshot")
parser.add_argument("--resume-session", type=Path, default=None, help="Path to saved session JSON to resume")
parser.add_argument("--resume-latest", action="store_true", help="Resume latest saved session snapshot")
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

if args.check_keybindings:
    validation = validate_keybindings_config(
        override_path=args.keybindings,
        workspace_root=resolved_workspace,
    )
    print(format_keybindings_report(validation))
    if not validation.is_valid:
        sys.exit(1)
    return

kb_config = load_keybindings_config(
    override_path=args.keybindings,
    workspace_root=resolved_workspace,
)

state = (
    load_workspace_artifacts(resolved_workspace, staged_dir=args.staged)
    if args.staged is not None
    else build_default_session(resolved_workspace)
)

store_dir = default_session_store_dir(resolved_workspace)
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

if args.save_session is not None:
    saved_path = save_session_state(state, snapshot_path=args.save_session)
    print(f"Saved session state to {saved_path}")

if args.export is not None:
    controller.export_payload(args.export)
    print(f"Exported review state to {args.export}")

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

### 3. CLI & Keybindings Validator Tests (`tests/test_keybindings.py`)

```python
import sys
from pathlib import Path
import pytest

from ez_finisher.cli import main
from ez_finisher.ui.keybindings import format_keybindings_report, validate_keybindings_config


def test_check_keybindings_valid_and_duplicate_detection(tmp_path: Path, capsys, monkeypatch) -> None:
    valid_toml = tmp_path / "config" / "default_keybindings.toml"
    valid_toml.parent.mkdir(parents=True)
    valid_toml.write_text(
        """
[meta]
profile = "ci_profile"

[picker]
approve_item = ["y"]
reject_item = ["n"]

[detail_viewer]
add_comment = ["c"]
delete_comment = ["d"]
""",
        encoding="utf-8",
    )

    monkeypatch.setattr(sys, "argv", ["ez-finisher", "--workspace", str(tmp_path), "--check-keybindings"])
    main()
    captured = capsys.readouterr().out
    assert "Keybindings Validation: VALID" in captured
    assert "[picker]" in captured
    assert "[detail_viewer]" in captured

    # Introduce an intra-mode duplicate key collision ('y' bound to both approve_item and reject_item)
    bad_toml = tmp_path / "bad_keys.toml"
    bad_toml.write_text(
        """
[picker]
approve_item = ["y"]
reject_item = ["y"]
""",
        encoding="utf-8",
    )
    bad_res = validate_keybindings_config(config_path=bad_toml)
    assert bad_res.is_valid is False
    report_text = format_keybindings_report(bad_res)
    assert "Keybindings Validation: INVALID" in report_text
    assert "Duplicate key 'y'" in report_text

    monkeypatch.setattr(
        sys,
        "argv",
        ["ez-finisher", "--workspace", str(tmp_path), "--keybindings", str(bad_toml), "--check-keybindings"],
    )
    with pytest.raises(SystemExit) as exc_info:
        main()
    assert exc_info.value.code == 1

```