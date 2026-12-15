## Configurable Keybindings Loader (`src/ez_finisher/ui/keybindings.py`)

Externalizing keyboard shortcuts into `config/default_keybindings.toml` (and user overrides such as `.ez_finisher/keybindings.toml` or `~/.config/ez_finisher/keybindings.toml`) decouples ergonomic terminal muscle memory from `InteractiveReviewApp` event dispatch. Users can adapt navigation (`j`/`k` vs. arrow keys), bulk review hotkeys (`Shift+A` / `Shift+R`), inline action cycling (`h`/`l`), quick previews (`p`), line commenting (`c`/`d`), Mermaid rendering cycling (`m`), and zoom scaling (`ctrl+=` / `ctrl+-`) to match their keyboard layout, terminal emulator escape translation, or Vim/Emacs/standard workflow without editing application source code.

### Key Normalization & Precedence Rules

1. **TOML Parser Compatibility (`tomllib` / `tomli`)**: Uses Python 3.11+ `tomllib` when available and falls back cleanly to `tomli` on Python 3.10.
2. **Layered Configuration Precedence**: Starts with built-in fallback defaults so `ez_finisher` always boots even in minimal environments, layers `config/default_keybindings.toml` (packaged or repository-relative), and optionally merges a user-level or workspace-level override TOML file.
3. **Key Token Normalization**: Normalizes human-readable key names such as `shift+a` -> `A`, `shift+r` -> `R`, `shift+g` -> `G`, `ctrl+=` -> `c-=`, `ctrl+-` -> `c--`, `pageup` -> `pageup`, `pagedown` -> `pagedown`, and `escape` -> `escape`, while preserving valid `prompt_toolkit` key binding names and ignoring empty or malformed entries safely.
4. **Action Mapping & Introspection**: Exposes a typed `KeybindingConfig` dataclass with `picker` and `detail_viewer` dictionaries (`dict[str, list[str]]`), allowing both `InteractiveReviewApp` and dynamic footer/help bar renderers to inspect the active shortcut bound to each action.

### Implementation (`src/ez_finisher/ui/keybindings.py`)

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


def discover_default_keybinding_path(workspace_root: Path | None = None) -> Path | None:
    """Locate `config/default_keybindings.toml` relative to the package or workspace."""
    candidates: list[Path] = []
    here = Path(__file__).resolve()
    # Walk up from src/ez_finisher/ui/keybindings.py to repo root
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
    resolved_default = config_path.resolve() if config_path is not None else discover_default_keybinding_path(workspace_root)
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

```

---

## Updating `InteractiveReviewApp` (`src/ez_finisher/ui/app_loop.py`)

`InteractiveReviewApp` now accepts an optional `keybindings: KeybindingConfig | None = None` (automatically calling `load_keybindings_config(workspace_root=self.state.workspace_root)` when omitted) and registers every picker and detail viewer key binding dynamically from `self.keybindings`. That way, changing `approve_item = ["a"]` or `toggle_preview = ["space"]` in `config/default_keybindings.toml` takes effect immediately in the running TUI without altering application handlers.

```python
from __future__ import annotations

from dataclasses import dataclass, field
from enum import Enum
from pathlib import Path
from typing import Callable

from prompt_toolkit.application import Application
from prompt_toolkit.filters import Condition
from prompt_toolkit.formatted_text import FormattedText
from prompt_toolkit.key_binding import KeyBindings
from prompt_toolkit.layout import HSplit, Layout, Window
from prompt_toolkit.layout.controls import BufferControl, FormattedTextControl
from prompt_toolkit.styles import Style

from ..models import ArtifactItem, ArtifactKind, MermaidRenderMode, ReviewSessionState, ReviewStatus
from ..renderers.diff_viewer import build_quick_preview, format_detail_lines
from ..renderers.media_drawer import open_in_native_viewer
from ..renderers.mermaid_renderer import (
    DEFAULT_MERMAID_IMAGE_ID,
    clear_mermaid_diagram,
    extract_mermaid_blocks,
    render_mermaid_diagram,
)
from ..session_store import save_session_state
from ..state import ArtifactReviewController
from .comment_buffer import CommentEditorSession, create_comment_buffer
from .keybindings import KeybindingConfig, load_keybindings_config
from .picker_overlay import INLINE_ACTIONS, render_picker_header, status_icon


class UIMode(str, Enum):
    PICKER = "picker"
    DETAIL = "detail"
    COMMENT = "comment"


@dataclass
class _EntryRow:
    """Flattened visual row in the picker: either an actionable artifact, Media header, or media item."""

    entry_type: str  # "artifact" | "media_header" | "media_item"
    label: str
    artifact: ArtifactItem | None = None
    path: Path | None = None


@dataclass
class InteractiveReviewApp:
    state: ReviewSessionState
    keybindings_config: KeybindingConfig | None = None
    controller: ArtifactReviewController = field(init=False)
    mode: UIMode = UIMode.PICKER
    selected_row_idx: int = 0
    focused_action_idx: int = 0
    preview_open_ids: set[str] = field(default_factory=set)
    active_artifact: ArtifactItem | None = None
    cursor_line: int = 1
    scroll_offset: int = 0
    status_banner: str = ""
    pending_escape_output: str = ""
    mermaid_image_id: int = DEFAULT_MERMAID_IMAGE_ID
    comment_session: CommentEditorSession = field(init=False)
    session_snapshot_path: Path | None = None
    on_submit: Callable[[ReviewSessionState], None] | None = None

    def __post_init__(self) -> None:
        self.controller = ArtifactReviewController(self.state)
        if self.keybindings_config is None:
            self.keybindings_config = load_keybindings_config(workspace_root=self.state.workspace_root)
        self.comment_session = CommentEditorSession(
            artifact_id="",
            line_number=1,
            buffer=create_comment_buffer(),
        )

    def _emit_kitty_cleanup(self, event=None) -> str:
        """Emit Kitty `a=d` delete sequence for the active Mermaid image ID."""
        delete_seq = clear_mermaid_diagram(image_id=self.mermaid_image_id, free_data=True)
        self.pending_escape_output = delete_seq
        if event is not None and hasattr(event, "app") and getattr(event.app, "output", None) is not None:
            try:
                event.app.output.write_raw(delete_seq)
                event.app.output.flush()
            except Exception:
                pass
        return delete_seq

    def _build_picker_entries(self) -> list[_EntryRow]:
        entries: list[_EntryRow] = []
        for item in self.state.actionable_items():
            entries.append(_EntryRow(entry_type="artifact", label=item.relative_path, artifact=item))
        media = self.state.media_items()
        if media:
            caret = "▾" if self.state.media_drawer_expanded else "▸"
            entries.append(
                _EntryRow(
                    entry_type="media_header",
                    label=f"{caret} Media ({len(media)} assets)",
                )
            )
            if self.state.media_drawer_expanded:
                for m_item in media:
                    entries.append(
                        _EntryRow(
                            entry_type="media_item",
                            label=f"  • {m_item.relative_path}",
                            artifact=m_item,
                            path=self.state.workspace_root / m_item.relative_path,
                        )
                    )
        return entries

    def _current_entry(self) -> _EntryRow | None:
        entries = self._build_picker_entries()
        if not entries:
            return None
        self.selected_row_idx = max(0, min(self.selected_row_idx, len(entries) - 1))
        return entries[self.selected_row_idx]

    def _open_detail(self, item: ArtifactItem) -> None:
        self.active_artifact = item
        self.cursor_line = 1
        self.scroll_offset = 0
        self.pending_escape_output = ""
        self.mode = UIMode.DETAIL
        self.status_banner = f"Opened {item.relative_path}"

    def _exit_detail_to_picker(self, event=None) -> None:
        """Clear any rendered Kitty diagram and return to the artifact picker."""
        self._emit_kitty_cleanup(event=event)
        self.mode = UIMode.PICKER
        self.status_banner = "Returned to artifact picker (cleared Kitty image)"

    def _execute_picker_action(self) -> None:
        entry = self._current_entry()
        if entry is None:
            return

        if entry.entry_type == "media_header":
            expanded = self.controller.toggle_media_drawer()
            self.status_banner = "Media drawer expanded" if expanded else "Media drawer collapsed"
            return

        if entry.entry_type == "media_item":
            target = entry.path or (self.state.workspace_root / entry.artifact.relative_path)  # type: ignore[union-attr]
            launched = open_in_native_viewer(target)
            self.status_banner = (
                f"Opened {target.name} in native viewer"
                if launched
                else f"Media file not found on disk: {target}"
            )
            return

        assert entry.artifact is not None
        action = INLINE_ACTIONS[self.focused_action_idx % len(INLINE_ACTIONS)]
        if action == "open":
            self._open_detail(entry.artifact)
        elif action == "approve":
            self.controller.set_status(entry.artifact.artifact_id, ReviewStatus.APPROVED)
            self.status_banner = f"Approved {entry.artifact.relative_path}"
        elif action == "reject":
            self.controller.set_status(entry.artifact.artifact_id, ReviewStatus.REJECTED)
            self.status_banner = f"Rejected {entry.artifact.relative_path}"

    def _render_picker_text(self) -> FormattedText:
        cfg = self.keybindings_config or load_keybindings_config(workspace_root=self.state.workspace_root)
        lines: list[tuple[str, str]] = []
        header = render_picker_header(self.state)
        lines.append(("class:header", header + "\n"))
        lines.append(("class:rule", "─" * 100 + "\n"))

        entries = self._build_picker_entries()
        if not entries:
            lines.append(("class:muted", "No artifacts queued for review.\n"))
        else:
            for idx, entry in enumerate(entries):
                is_selected = idx == self.selected_row_idx
                pointer = "›" if is_selected else " "

                if entry.entry_type == "artifact" and entry.artifact is not None:
                    item = entry.artifact
                    marker = status_icon(item.status)
                    new_prefix = "new " if item.is_new_file else ""
                    style_tag = "class:selected" if is_selected else ""
                    lines.append((style_tag, f"{pointer} {marker} {new_prefix}{item.relative_path}"))
                    if is_selected:
                        for b_idx, act in enumerate(INLINE_ACTIONS):
                            btn_label = f"[{act}]" if b_idx == self.focused_action_idx else act
                            btn_style = "class:action-active" if b_idx == self.focused_action_idx else "class:action"
                            lines.append((btn_style, f"  {btn_label}"))
                    lines.append(("", "\n"))

                    if item.artifact_id in self.preview_open_ids:
                        preview = build_quick_preview(item, max_lines=12, indent="    ")
                        lines.append(("class:preview", preview + "\n"))
                else:
                    style_tag = "class:selected" if is_selected else "class:media"
                    lines.append((style_tag, f"{pointer} {entry.label}\n"))

        if self.status_banner:
            lines.append(("class:banner", f"\nStatus: {self.status_banner}\n"))

        nav_hint = cfg.primary_hint("picker", "scroll_down", "j")
        approve_hint = cfg.primary_hint("picker", "approve_item", "y")
        reject_hint = cfg.primary_hint("picker", "reject_item", "n")
        bulk_approve_hint = cfg.primary_hint("picker", "approve_all", "A")
        preview_hint = cfg.primary_hint("picker", "toggle_preview", "p")
        submit_hint = cfg.primary_hint("picker", "close_and_submit", "escape")
        lines.append((
            "class:footer",
            f"\nProfile [{cfg.profile}]: ↑/↓/{nav_hint} Navigate · {approve_hint}/{reject_hint} Approve/reject · "
            f"{bulk_approve_hint} Approve all · {preview_hint} Preview · {submit_hint} Submit\n",
        ))
        return FormattedText(lines)

    def _render_detail_text(self) -> FormattedText:
        cfg = self.keybindings_config or load_keybindings_config(workspace_root=self.state.workspace_root)
        item = self.active_artifact
        if item is None:
            return FormattedText([("class:muted", "No artifact selected.")])

        all_lines = item.content.splitlines() or ["(empty file)"]
        total = len(all_lines)
        self.cursor_line = max(1, min(self.cursor_line, total))
        window_height = 24
        self.scroll_offset = max(0, min(self.scroll_offset, max(0, total - window_height)))
        start = self.scroll_offset + 1
        end = min(total, self.scroll_offset + window_height)

        pct = int((self.cursor_line / max(1, total)) * 100)
        header = (
            f"{item.relative_path}   [{pct}%  L{self.cursor_line}  {start}-{end}/{total}] "
            f"| status={item.status.value} | mermaid={self.state.mermaid_mode.value} | zoom={self.state.zoom_percent}%\n"
        )
        out: list[tuple[str, str]] = [("class:header", header), ("class:rule", "─" * 100 + "\n")]

        formatted = format_detail_lines(
            item,
            start_line=start,
            end_line=end,
            show_gutter=self.state.show_line_gutter,
        )
        for line in formatted:
            marker_prefix = f"{self.cursor_line:>4}  "
            is_cursor = line.startswith(marker_prefix) or (
                not self.state.show_line_gutter and line == all_lines[self.cursor_line - 1]
            )
            out.append(("class:cursor-line" if is_cursor else "", line + "\n"))

        blocks = extract_mermaid_blocks(item.content)
        if blocks and item.kind == ArtifactKind.PLAN_MARKDOWN:
            out.append(("class:rule", "\n--- Mermaid Diagram Preview ---\n"))
            cursor_row = max(1, self.cursor_line - self.scroll_offset + 2)
            cursor_col = 5 if self.state.show_line_gutter else 1
            rendered_diagram = render_mermaid_diagram(
                blocks[0],
                mode=self.state.mermaid_mode,
                zoom_percent=self.state.zoom_percent,
                emit_escape_sequences=True,
                cursor_row=cursor_row if self.state.mermaid_mode == MermaidRenderMode.KITTY else None,
                cursor_col=cursor_col if self.state.mermaid_mode == MermaidRenderMode.KITTY else None,
                image_id=self.mermaid_image_id,
            )
            out.append(("class:diagram", rendered_diagram + "\n"))

        if self.status_banner:
            out.append(("class:banner", f"\n{self.status_banner}\n"))

        comment_hint = cfg.primary_hint("detail_viewer", "add_comment", "c")
        mermaid_hint = cfg.primary_hint("detail_viewer", "cycle_mermaid_mode", "m")
        gutter_hint = cfg.primary_hint("detail_viewer", "toggle_gutter", "l")
        close_hint = cfg.primary_hint("detail_viewer", "close_viewer", "escape")
        out.append((
            "class:footer",
            f"\n↑/↓ scroll · pgup/pgdown page · g/G top/bottom · {comment_hint} comment · "
            f"{mermaid_hint} mermaid · ctrl+=/ctrl+- zoom · {gutter_hint} gutter · {close_hint} back\n",
        ))
        return FormattedText(out)

    def _register_keys(self, kb: KeyBindings, keys: list[str], filter_cond: Condition, handler) -> None:
        """Bind a list of key sequences from configuration to a single handler."""
        for key_seq in keys:
            kb.add(key_seq, filter=filter_cond)(handler)

    def _build_keybindings(self, app: Application) -> KeyBindings:
        cfg = self.keybindings_config or load_keybindings_config(workspace_root=self.state.workspace_root)
        kb = KeyBindings()
        is_picker = Condition(lambda: self.mode == UIMode.PICKER)
        is_detail = Condition(lambda: self.mode == UIMode.DETAIL)
        is_comment = Condition(lambda: self.mode == UIMode.COMMENT)

        # --- Picker bindings from config ---
        def _picker_up(event) -> None:
            entries = self._build_picker_entries()
            if entries:
                self.selected_row_idx = (self.selected_row_idx - 1) % len(entries)

        def _picker_down(event) -> None:
            entries = self._build_picker_entries()
            if entries:
                self.selected_row_idx = (self.selected_row_idx + 1) % len(entries)

        def _action_left(event) -> None:
            self.focused_action_idx = (self.focused_action_idx - 1) % len(INLINE_ACTIONS)

        def _action_right(event) -> None:
            self.focused_action_idx = (self.focused_action_idx + 1) % len(INLINE_ACTIONS)

        def _toggle_preview(event) -> None:
            entry = self._current_entry()
            if entry and entry.artifact:
                aid = entry.artifact.artifact_id
                if aid in self.preview_open_ids:
                    self.preview_open_ids.remove(aid)
                    self.status_banner = f"Closed preview for {entry.artifact.relative_path}"
                else:
                    self.preview_open_ids.add(aid)
                    self.status_banner = f"Opened 12-line preview for {entry.artifact.relative_path}"

        def _approve_one(event) -> None:
            entry = self._current_entry()
            if entry and entry.artifact and entry.artifact.is_actionable:
                self.controller.set_status(entry.artifact.artifact_id, ReviewStatus.APPROVED)
                self.status_banner = f"Approved {entry.artifact.relative_path}"

        def _reject_one(event) -> None:
            entry = self._current_entry()
            if entry and entry.artifact and entry.artifact.is_actionable:
                self.controller.set_status(entry.artifact.artifact_id, ReviewStatus.REJECTED)
                self.status_banner = f"Rejected {entry.artifact.relative_path}"

        def _approve_all(event) -> None:
            count = self.controller.approve_all_pending()
            self.status_banner = f"Bulk-approved {count} pending artifact(s)"

        def _reject_all(event) -> None:
            count = self.controller.reject_all_pending()
            self.status_banner = f"Bulk-rejected {count} pending artifact(s)"

        def _picker_enter(event) -> None:
            self._execute_picker_action()

        def _picker_escape(event) -> None:
            self._emit_kitty_cleanup(event=event)
            if self.session_snapshot_path is not None:
                save_session_state(self.state, snapshot_path=self.session_snapshot_path)
            if self.on_submit:
                self.on_submit(self.state)
            app.exit(result=self.state)

        self._register_keys(kb, cfg.keys_for_picker("scroll_up"), is_picker, _picker_up)
        self._register_keys(kb, cfg.keys_for_picker("scroll_down"), is_picker, _picker_down)
        self._register_keys(kb, cfg.keys_for_picker("switch_button_left"), is_picker, _action_left)
        self._register_keys(kb, cfg.keys_for_picker("switch_button_right"), is_picker, _action_right)
        self._register_keys(kb, cfg.keys_for_picker("toggle_preview"), is_picker, _toggle_preview)
        self._register_keys(kb, cfg.keys_for_picker("approve_item"), is_picker, _approve_one)
        self._register_keys(kb, cfg.keys_for_picker("reject_item"), is_picker, _reject_one)
        self._register_keys(kb, cfg.keys_for_picker("approve_all"), is_picker, _approve_all)
        self._register_keys(kb, cfg.keys_for_picker("reject_all"), is_picker, _reject_all)
        self._register_keys(kb, cfg.keys_for_picker("confirm_action"), is_picker, _picker_enter)
        self._register_keys(kb, cfg.keys_for_picker("close_and_submit"), is_picker, _picker_escape)

        # --- Detail viewer bindings from config ---
        def _detail_up(event) -> None:
            self.cursor_line = max(1, self.cursor_line - 1)
            if self.cursor_line <= self.scroll_offset:
                self.scroll_offset = max(0, self.cursor_line - 1)

        def _detail_down(event) -> None:
            total = max(1, len((self.active_artifact.content if self.active_artifact else "").splitlines()))
            self.cursor_line = min(total, self.cursor_line + 1)
            if self.cursor_line > self.scroll_offset + 24:
                self.scroll_offset = min(max(0, total - 24), self.cursor_line - 24)

        def _detail_page_up(event) -> None:
            self.scroll_offset = max(0, self.scroll_offset - 20)
            self.cursor_line = max(1, self.cursor_line - 20)

        def _detail_page_down(event) -> None:
            total = max(1, len((self.active_artifact.content if self.active_artifact else "").splitlines()))
            self.scroll_offset = min(max(0, total - 24), self.scroll_offset + 20)
            self.cursor_line = min(total, self.cursor_line + 20)

        def _detail_top(event) -> None:
            self.cursor_line = 1
            self.scroll_offset = 0

        def _detail_bottom(event) -> None:
            total = max(1, len((self.active_artifact.content if self.active_artifact else "").splitlines()))
            self.cursor_line = total
            self.scroll_offset = max(0, total - 24)

        def _toggle_gutter(event) -> None:
            self.state.show_line_gutter = not self.state.show_line_gutter
            self.status_banner = f"Line gutter {'enabled' if self.state.show_line_gutter else 'hidden'}"

        def _cycle_mermaid(event) -> None:
            prev_mode = self.state.mermaid_mode
            mode = self.controller.cycle_mermaid_mode()
            cleanup_msg = ""
            if prev_mode == MermaidRenderMode.KITTY and mode != MermaidRenderMode.KITTY:
                self._emit_kitty_cleanup(event=event)
                cleanup_msg = " (cleared Kitty image)"
            self.status_banner = f"Mermaid render mode: {mode.value}{cleanup_msg}"

        def _zoom_in(event) -> None:
            z = self.controller.adjust_zoom(+15)
            self.status_banner = f"Zoom: {z}%"

        def _zoom_out(event) -> None:
            z = self.controller.adjust_zoom(-15)
            self.status_banner = f"Zoom: {z}%"

        def _open_comment_editor(event) -> None:
            if self.active_artifact:
                self.comment_session.open_for_line(self.active_artifact, self.cursor_line)
                self.mode = UIMode.COMMENT
                app.layout.focus(self.comment_session.buffer)

        def _delete_comment(event) -> None:
            if self.active_artifact and self.controller.delete_comment(
                self.active_artifact.artifact_id, self.cursor_line
            ):
                self.status_banner = f"Deleted comment on line {self.cursor_line}"

        def _detail_escape(event) -> None:
            self._exit_detail_to_picker(event=event)

        self._register_keys(kb, cfg.keys_for_detail("scroll_up"), is_detail, _detail_up)
        self._register_keys(kb, cfg.keys_for_detail("scroll_down"), is_detail, _detail_down)
        self._register_keys(kb, cfg.keys_for_detail("page_up"), is_detail, _detail_page_up)
        self._register_keys(kb, cfg.keys_for_detail("page_down"), is_detail, _detail_page_down)
        self._register_keys(kb, cfg.keys_for_detail("jump_top"), is_detail, _detail_top)
        self._register_keys(kb, cfg.keys_for_detail("jump_bottom"), is_detail, _detail_bottom)
        self._register_keys(kb, cfg.keys_for_detail("toggle_gutter"), is_detail, _toggle_gutter)
        self._register_keys(kb, cfg.keys_for_detail("cycle_mermaid_mode"), is_detail, _cycle_mermaid)
        self._register_keys(kb, cfg.keys_for_detail("zoom_in"), is_detail, _zoom_in)
        self._register_keys(kb, cfg.keys_for_detail("zoom_out"), is_detail, _zoom_out)
        self._register_keys(kb, cfg.keys_for_detail("add_comment"), is_detail, _open_comment_editor)
        self._register_keys(kb, cfg.keys_for_detail("delete_comment"), is_detail, _delete_comment)
        self._register_keys(kb, cfg.keys_for_detail("close_viewer"), is_detail, _detail_escape)

        # --- Comment editor buffer bindings ---
        @kb.add("escape", filter=is_comment)
        def _comment_save_and_close(event) -> None:
            saved = self.comment_session.commit(self.controller)
            self.mode = UIMode.DETAIL
            self.status_banner = (
                f"Saved comment on line {self.comment_session.line_number}"
                if saved
                else f"Cleared empty comment on line {self.comment_session.line_number}"
            )

        @kb.add("c-c", filter=is_comment)
        def _comment_cancel(event) -> None:
            self.comment_session.cancel()
            self.mode = UIMode.DETAIL
            self.status_banner = "Comment edit cancelled"

        return kb

    def run(self) -> ReviewSessionState:
        picker_control = FormattedTextControl(text=self._render_picker_text)
        detail_control = FormattedTextControl(text=self._render_detail_text)
        comment_prompt_control = FormattedTextControl(
            text=lambda: FormattedText([
                (
                    "class:comment-header",
                    f"Inline Comment @ L{self.comment_session.line_number} (Esc to save & submit · Ctrl+C to cancel):",
                )
            ])
        )
        comment_buffer_control = BufferControl(buffer=self.comment_session.buffer)

        root_container = HSplit([
            Window(
                content=picker_control,
                dont_extend_height=False,
                style=Condition(lambda: self.mode == UIMode.PICKER),
            ),
            Window(
                content=detail_control,
                dont_extend_height=False,
                style=Condition(lambda: self.mode == UIMode.DETAIL),
            ),
            HSplit(
                [
                    Window(content=comment_prompt_control, height=1),
                    Window(content=comment_buffer_control, height=6, wrap_lines=True),
                ],
                style=Condition(lambda: self.mode == UIMode.COMMENT),
            ),
        ])

        style = Style.from_dict({
            "header": "bold cyan",
            "rule": "dim",
            "muted": "italic grey",
            "selected": "bold bg:#1f2937 #ffffff",
            "action": "#9ca3af",
            "action-active": "bold #34d399",
            "preview": "#d1d5db",
            "media": "#60a5fa",
            "cursor-line": "bold bg:#1e3a5f #f9fafb",
            "diagram": "#a7f3d0",
            "banner": "bold #fbbf24",
            "footer": "reverse",
            "comment-header": "bold #f472b6",
        })

        application = Application(
            layout=Layout(root_container),
            key_bindings=KeyBindings(),
            style=style,
            full_screen=True,
        )
        application.key_bindings = self._build_keybindings(application)

        try:
            result = application.run()
            return result or self.state
        finally:
            self._emit_kitty_cleanup()

```

---

## Reviewing Artifacts, Collaboration, and Co-Steering

Audit generated code, review implementation proposals, attach line-level feedback comments, and verify visual media assets before applying edits to your local filesystem.

### Collaboration and Co-Steering

An **artifact** is a structured deliverable created by the agent to accomplish its task and communicate its progress, architectural trade-offs, and reasoning to you. Artifacts include rich Markdown outlines (such as implementation plans, release notes, and operational runbooks), unified code diffs, architecture diagrams, and visual media files.

As autonomous agents operate with higher autonomy over longer horizons and multi-step engineering workflows, artifacts enable asynchronous collaboration. You do not need to carefully monitor every individual tool execution synchronously. Instead, you review coherent deliverables at key milestones.

Because autonomous agents can occasionally go off-course, over-complicate abstractions, or introduce subtle edge-case bugs, the artifact workflow serves as a critical interactive co-steering mechanism. Depending on your session configuration, the agent pauses at intermediate milestones, allowing you to inspect proposed plans or code edits, provide inline comments, and redirect the agent before any changes are physically written to your local filesystem.

The TUI partitions these assets into two interactive layers:

* **Artifact picker overlay**: A high-level checklist menu containing review status markers, quick 12-line preview toggles, bulk actions, and collapsible folders or drawers.
* **Artifact detail viewer**: A full-screen code and document audit interface supporting inline line-level commenting, line-number gutters, and multi-mode diagram rendering with zoom scaling.

---

## Overview of `/artifact`

When the agent produces or modifies files, a notification updates in your TUI status bar (`/artifact to review`). Press `ctrl+r` inside the prompt box to open the full-screen **Artifact Picker** panel.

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
| **`↑`** / **`↓`** | `nav.scroll_line` | Scrolls highlighted selections up and down through the list of entries (`j`/`k` also supported). |
| **`h`** / **`l`** | `nav.switch_button` | Focuses and toggles between inline row buttons: **open**, **approve**, and **reject** (Left/Right arrows also supported). |
| **`p`** | `confirm.preview` | Toggles a **quick inline file preview**. This opens a 12-line truncated and indented code or diff block preview directly under the selected row. |
| **`y`** | `confirm.approve` | Instantly approves the highlighted file. The status marker updates to a green checkmark (`✓ approved`). |
| **`n`** | `confirm.reject` | Instantly rejects the highlighted file. The status marker updates to a red cross (`✗ rejected`). |
| **`Shift+A`** | `confirm.approve_all` | Bulk-approves all pending actionable files in one action. |
| **`Shift+R`** | `confirm.reject_all` | Bulk-rejects all pending actionable files in one action. |
| **`Enter`** | `nav.confirm` | Executes the active focused button. If the `open` button is focused, it launches the full-screen detail viewer. |
| **`Esc`** | `nav.escape` | Saves your active review state, submits approvals, rejections, and comments back to the agent thread, and returns focus to the prompt box. |

### Code Files and Visual Media

To organize workspace assets cleanly, the picker separates files by format type:

* **Actionable code files**: Standard programming code, configuration files, and Markdown plans or reports that require explicit review decisions (`approved`, `rejected`, or `pending`) and support inline line-level comments.
* **Collapsible media drawer**: Visual asset files (such as `.png`, `.jpg`, `.jpeg`, `.webp`, `.svg`, `.mp4`, or `.webm` media) are grouped into a dedicated **Media** drawer header. Use the following actions to interact with media items:
* Highlight the **Media** header row and press `Enter` to expand or collapse the drawer list (`▸ Media (...)` when collapsed, `▾ Media (...)` when expanded).
* Highlight a specific media item and press `Enter` to open the file inside your operating system's native media viewer.



---

## Viewing an Artifact

To launch a close audit of a file's code structure, diff, or proposed logic, select `open` (or press `Enter` directly on a highlighted code row) to open the **Artifact Detail Viewer**.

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
2. Press `c` to open an inline, multi-line text editor buffer attached directly to that line number.
3. Draft your descriptive feedback—such as missing error handling, concurrency bounds, or test assertions—and press `Esc` to save and submit the comment. The line is updated with a visual comment indicator (`💬`).
4. To delete your active feedback, position your cursor on the commented line and press `d` (or clear the buffer text and press `Esc`).

### Custom Mermaid Diagram Rendering

If the active document contains structured system flowcharts, database relationships, or architectural layouts, use the following controls:

* **Cycle render modes (`m`)**: Press `m` to cycle through the following visual rendering modes:
* **ASCII box art** (default): Renders diagrams as clean, high-performance text art compatible with all shells.
* **Kitty graphics image**: Renders diagrams natively as inline graphics within Kitty-compatible terminal emulators using chunked escape sequences and automatic cleanup (`a=d`) on mode exit.
* **Raw code**: Shows the raw Markdown code block fences (````mermaid`).


* **Zooming graphics**: When Kitty graphics image mode is active, press `ctrl+=` to zoom in and scale up the image, and `ctrl+-` to zoom out.

Press `Esc` to close the detail viewer, clear active inline graphics, and return to the primary picker checklist.

---

## Keybinding Configuration Tests (`tests/test_keybindings.py`)

```python
from pathlib import Path

from ez_finisher.cli import build_default_session
from ez_finisher.ui.app_loop import InteractiveReviewApp
from ez_finisher.ui.keybindings import load_keybindings_config, normalize_key_token


def test_normalize_key_tokens() -> None:
    assert normalize_key_token("shift+a") == "A"
    assert normalize_key_token("shift+r") == "R"
    assert normalize_key_token("shift+g") == "G"
    assert normalize_key_token("ctrl+=") == "c-="
    assert normalize_key_token("ctrl+-") == "c--"
    assert normalize_key_token("escape") == "escape"


def test_custom_toml_overrides_app_keybindings(tmp_path: Path) -> None:
    custom_toml = tmp_path / "custom_keys.toml"
    custom_toml.write_text(
        """
[meta]
profile = "custom_ergo"

[picker]
approve_item = ["a"]
toggle_preview = ["space"]

[detail_viewer]
cycle_mermaid_mode = ["M"]
""",
        encoding="utf-8",
    )

    cfg = load_keybindings_config(config_path=custom_toml)
    assert cfg.profile == "custom_ergo"
    assert cfg.keys_for_picker("approve_item") == ["a"]
    assert cfg.keys_for_picker("toggle_preview") == ["space"]
    assert cfg.keys_for_detail("cycle_mermaid_mode") == ["M"]

    state = build_default_session(tmp_path)
    app = InteractiveReviewApp(state=state, keybindings_config=cfg)
    rendered = "".join(text for _, text in app._render_picker_text())
    assert "custom_ergo" in rendered

```

---

## Next Steps

Configure settings preferences and review agent autonomy parameters:

* **[Managing conversations](https://www.google.com/search?q=/docs/cli/conversations)**: Resume prior sessions and fork branches.
* **[Settings, rendering, and keybindings](https://www.google.com/search?q=/docs/cli/settings)**: Customize keyboard hotkeys and visual buffers.
* **[Permissions and sandbox](https://www.google.com/search?q=/docs/cli/sandbox)**: Configure security parameters and containment lists.

## Loading Configurable Keybindings into `InteractiveReviewApp`

To make keyboard shortcuts configurable without editing `app_loop.py`, we can add a keybinding loader (`src/ez_finisher/keybindings_loader.py`) that reads `config/default_keybindings.toml` (using `tomllib` on Python 3.11+ or `tomli` on Python 3.10), normalizes key names (such as `shift+a` -> `A`, `ctrl+=` -> `c-=`, `pageup` -> `pageup`), falls back to safe defaults if keys or files are missing, and binds them dynamically inside `InteractiveReviewApp`.

---

## Keybinding Loader (`src/ez_finisher/keybindings_loader.py`)

```python
from __future__ import annotations

from dataclasses import dataclass, field
from pathlib import Path
from typing import Any

try:
    import tomllib  # type: ignore[attr-defined]
except ModuleNotFoundError:  # pragma: no cover
    import tomli as tomllib  # type: ignore[no-redef]


DEFAULT_PICKER_BINDINGS: dict[str, list[str]] = {
    "scroll_up": ["up", "k"],
    "scroll_down": ["down", "j"],
    "switch_button_left": ["left", "h"],
    "switch_button_right": ["right", "l"],
    "toggle_preview": ["p"],
    "approve_item": ["y"],
    "reject_item": ["n"],
    "approve_all": ["shift+a"],
    "reject_all": ["shift+r"],
    "confirm_action": ["enter"],
    "close_and_submit": ["escape"],
}

DEFAULT_DETAIL_BINDINGS: dict[str, list[str]] = {
    "scroll_up": ["up", "k"],
    "scroll_down": ["down", "j"],
    "page_up": ["pageup"],
    "page_down": ["pagedown"],
    "jump_top": ["g"],
    "jump_bottom": ["shift+g"],
    "toggle_gutter": ["l"],
    "add_comment": ["c"],
    "delete_comment": ["d"],
    "cycle_mermaid_mode": ["m"],
    "zoom_in": ["ctrl+="],
    "zoom_out": ["ctrl+-"],
    "close_viewer": ["escape"],
}


def normalize_key_name(key: str) -> str:
    """Normalize TOML keybinding notation into prompt_toolkit key names."""
    token = key.strip().lower()
    if not token:
        return ""

    if token.startswith("shift+") and len(token) == 7:
        # e.g. "shift+a" -> "A", "shift+g" -> "G"
        return token[-1].upper()

    if token.startswith("ctrl+"):
        rest = token[5:]
        return f"c-{rest}"

    if token.startswith("alt+"):
        rest = token[4:]
        return f"escape-{rest}"

    return token


@dataclass(frozen=True)
class KeybindingConfig:
    """Loaded keybindings for picker and detail viewer modes."""

    picker: dict[str, list[str]] = field(default_factory=lambda: dict(DEFAULT_PICKER_BINDINGS))
    detail_viewer: dict[str, list[str]] = field(default_factory=lambda: dict(DEFAULT_DETAIL_BINDINGS))

    def keys_for(self, section: str, action: str) -> list[str]:
        table = self.picker if section == "picker" else self.detail_viewer
        raw_list = table.get(action)
        if not raw_list:
            fallback = (
                DEFAULT_PICKER_BINDINGS.get(action, [])
                if section == "picker"
                else DEFAULT_DETAIL_BINDINGS.get(action, [])
            )
            raw_list = fallback
        normalized = [normalize_key_name(k) for k in raw_list if normalize_key_name(k)]
        return normalized


def default_keybindings_path(workspace_root: Path | None = None) -> Path:
    """Resolve `config/default_keybindings.toml` relative to workspace or package root."""
    if workspace_root is not None:
        candidate = workspace_root.resolve() / "config" / "default_keybindings.toml"
        if candidate.exists():
            return candidate
    # Fallback relative to src/ez_finisher/keybindings_loader.py -> repo root
    repo_root = Path(__file__).resolve().parents[2]
    return repo_root / "config" / "default_keybindings.toml"


def load_keybindings_config(config_path: Path | None = None, workspace_root: Path | None = None) -> KeybindingConfig:
    """Load keybindings from `default_keybindings.toml`, merging overrides over defaults."""
    target = config_path or default_keybindings_path(workspace_root=workspace_root)
    picker_map = {k: list(v) for k, v in DEFAULT_PICKER_BINDINGS.items()}
    detail_map = {k: list(v) for k, v in DEFAULT_DETAIL_BINDINGS.items()}

    if target.exists() and target.is_file():
        data: dict[str, Any] = tomllib.loads(target.read_text(encoding="utf-8"))
        picker_section = data.get("picker")
        if isinstance(picker_section, dict):
            for action, keys in picker_section.items():
                if isinstance(keys, list) and all(isinstance(x, str) for x in keys):
                    picker_map[action] = list(keys)

        detail_section = data.get("detail_viewer")
        if isinstance(detail_section, dict):
            for action, keys in detail_section.items():
                if isinstance(keys, list) and all(isinstance(x, str) for x in keys):
                    detail_map[action] = list(keys)

    return KeybindingConfig(picker=picker_map, detail_viewer=detail_map)

```

---

## Wiring Keybindings into `InteractiveReviewApp` (`src/ez_finisher/ui/app_loop.py`)

A helper method `_bind_keys(kb, keys, filter_cond, handler)` registers every key listed for a given action in `KeybindingConfig`, letting users customize shortcuts in `config/default_keybindings.toml`.

```python
from ..keybindings_loader import KeybindingConfig, load_keybindings_config


def _bind_keys(kb: KeyBindings, keys: list[str], filter_cond: Condition, handler) -> None:
    for key in keys:
        kb.add(key, filter=filter_cond)(handler)

```

Inside `InteractiveReviewApp`:

```python
@dataclass
class InteractiveReviewApp:
    state: ReviewSessionState
    keybindings_config: KeybindingConfig | None = None
    # ... existing fields ...

    def __post_init__(self) -> None:
        if self.keybindings_config is None:
            self.keybindings_config = load_keybindings_config(workspace_root=self.state.workspace_root)
        self.controller = ArtifactReviewController(self.state)
        self.comment_session = CommentEditorSession(
            artifact_id="",
            line_number=1,
            buffer=create_comment_buffer(),
        )

```

And inside `_build_keybindings(self, app: Application) -> KeyBindings`:

```python
        cfg = self.keybindings_config or load_keybindings_config(workspace_root=self.state.workspace_root)

        def _picker_up(event) -> None:
            entries = self._build_picker_entries()
            if entries:
                self.selected_row_idx = (self.selected_row_idx - 1) % len(entries)

        _bind_keys(kb, cfg.keys_for("picker", "scroll_up"), is_picker, _picker_up)

        def _picker_down(event) -> None:
            entries = self._build_picker_entries()
            if entries:
                self.selected_row_idx = (self.selected_row_idx + 1) % len(entries)

        _bind_keys(kb, cfg.keys_for("picker", "scroll_down"), is_picker, _picker_down)

        def _action_left(event) -> None:
            self.focused_action_idx = (self.focused_action_idx - 1) % len(INLINE_ACTIONS)

        _bind_keys(kb, cfg.keys_for("picker", "switch_button_left"), is_picker, _action_left)

        def _action_right(event) -> None:
            self.focused_action_idx = (self.focused_action_idx + 1) % len(INLINE_ACTIONS)

        _bind_keys(kb, cfg.keys_for("picker", "switch_button_right"), is_picker, _action_right)

        def _toggle_preview(event) -> None:
            entry = self._current_entry()
            if entry and entry.artifact:
                aid = entry.artifact.artifact_id
                if aid in self.preview_open_ids:
                    self.preview_open_ids.remove(aid)
                    self.status_banner = f"Closed preview for {entry.artifact.relative_path}"
                else:
                    self.preview_open_ids.add(aid)
                    self.status_banner = f"Opened 12-line preview for {entry.artifact.relative_path}"

        _bind_keys(kb, cfg.keys_for("picker", "toggle_preview"), is_picker, _toggle_preview)

        def _approve_one(event) -> None:
            entry = self._current_entry()
            if entry and entry.artifact and entry.artifact.is_actionable:
                self.controller.set_status(entry.artifact.artifact_id, ReviewStatus.APPROVED)
                self.status_banner = f"Approved {entry.artifact.relative_path}"

        _bind_keys(kb, cfg.keys_for("picker", "approve_item"), is_picker, _approve_one)

        def _reject_one(event) -> None:
            entry = self._current_entry()
            if entry and entry.artifact and entry.artifact.is_actionable:
                self.controller.set_status(entry.artifact.artifact_id, ReviewStatus.REJECTED)
                self.status_banner = f"Rejected {entry.artifact.relative_path}"

        _bind_keys(kb, cfg.keys_for("picker", "reject_item"), is_picker, _reject_one)

        def _approve_all(event) -> None:
            count = self.controller.approve_all_pending()
            self.status_banner = f"Bulk-approved {count} pending artifact(s)"

        _bind_keys(kb, cfg.keys_for("picker", "approve_all"), is_picker, _approve_all)

        def _reject_all(event) -> None:
            count = self.controller.reject_all_pending()
            self.status_banner = f"Bulk-rejected {count} pending artifact(s)"

        _bind_keys(kb, cfg.keys_for("picker", "reject_all"), is_picker, _reject_all)

        def _picker_enter(event) -> None:
            self._execute_picker_action()

        _bind_keys(kb, cfg.keys_for("picker", "confirm_action"), is_picker, _picker_enter)

        def _picker_escape(event) -> None:
            self._emit_kitty_cleanup(event=event)
            if self.on_submit:
                self.on_submit(self.state)
            app.exit(result=self.state)

        _bind_keys(kb, cfg.keys_for("picker", "close_and_submit"), is_picker, _picker_escape)

```

And for `detail_viewer` bindings:

```python
        _bind_keys(kb, cfg.keys_for("detail_viewer", "scroll_up"), is_detail, _detail_up)
        _bind_keys(kb, cfg.keys_for("detail_viewer", "scroll_down"), is_detail, _detail_down)
        _bind_keys(kb, cfg.keys_for("detail_viewer", "page_up"), is_detail, _detail_page_up)
        _bind_keys(kb, cfg.keys_for("detail_viewer", "page_down"), is_detail, _detail_page_down)
        _bind_keys(kb, cfg.keys_for("detail_viewer", "jump_top"), is_detail, _detail_top)
        _bind_keys(kb, cfg.keys_for("detail_viewer", "jump_bottom"), is_detail, _detail_bottom)
        _bind_keys(kb, cfg.keys_for("detail_viewer", "toggle_gutter"), is_detail, _toggle_gutter)
        _bind_keys(kb, cfg.keys_for("detail_viewer", "cycle_mermaid_mode"), is_detail, _cycle_mermaid)
        _bind_keys(kb, cfg.keys_for("detail_viewer", "zoom_in"), is_detail, _zoom_in)
        _bind_keys(kb, cfg.keys_for("detail_viewer", "zoom_out"), is_detail, _zoom_out)
        _bind_keys(kb, cfg.keys_for("detail_viewer", "add_comment"), is_detail, _open_comment_editor)
        _bind_keys(kb, cfg.keys_for("detail_viewer", "delete_comment"), is_detail, _delete_comment)
        _bind_keys(kb, cfg.keys_for("detail_viewer", "close_viewer"), is_detail, _detail_escape)

```

---

## Test for Keybinding Config Loading (`tests/test_keybindings.py`)

```python
from pathlib import Path

from ez_finisher.keybindings_loader import load_keybindings_config, normalize_key_name


def test_normalize_and_load_custom_keybindings(tmp_path: Path) -> None:
    assert normalize_key_name("shift+a") == "A"
    assert normalize_key_name("ctrl+=") == "c-="
    assert normalize_key_name("j") == "j"

    cfg_dir = tmp_path / "config"
    cfg_dir.mkdir()
    toml_file = cfg_dir / "default_keybindings.toml"
    toml_file.write_text(
        """
[picker]
approve_item = ["enter", "y"]
toggle_preview = ["space"]

[detail_viewer]
cycle_mermaid_mode = ["alt+m"]
""",
        encoding="utf-8",
    )

    loaded = load_keybindings_config(config_path=toml_file)
    assert loaded.keys_for("picker", "approve_item") == ["enter", "y"]
    assert loaded.keys_for("picker", "toggle_preview") == ["space"]
    assert loaded.keys_for("detail_viewer", "cycle_mermaid_mode") == ["escape-m"]
    # Unspecified keys still inherit defaults
    assert loaded.keys_for("picker", "reject_item") == ["n"]

```