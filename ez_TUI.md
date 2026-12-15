## Interactive `prompt_toolkit` Event Loop Architecture

To deliver a responsive, zero-flicker Terminal User Interface (TUI) without heavy external layout engines, `ez_finisher` pairs `rich` syntax/Markdown formatting with a `prompt_toolkit` application loop (`Application`, `KeyBindings`, `Layout`, `Window`, `FormattedTextControl`, and a dedicated `Buffer` for multi-line inline comments).

The event loop coordinates three modes:

1. **Picker Mode (`/artifact` overlay)**: Navigate pending/approved/rejected artifacts (`↑`/`↓` or `j`/`k`), cycle inline actions (`open`, `approve`, `reject` via `h`/`l` or `←`/`→`), toggle 12-line previews (`p`), approve/reject immediately (`y`/`n`) or in bulk (`Shift+A`/`Shift+R`), expand/collapse the **Media** drawer (`Enter` on `Media` or media items), open the detail viewer (`Enter` on `open`), or submit state and exit (`Esc`).
2. **Detail Viewer Mode**: Inspect numbered lines or diff content (`j`/`k`/`↑`/`↓`, `PageUp`/`PageDown`, `g`/`Shift+G`), toggle the line-number gutter (`l`), cycle Mermaid rendering (`m` across `ascii`, `kitty`, `raw`), adjust zoom (`ctrl+=` / `ctrl+-`), open the comment buffer (`c`), delete a comment on the active line (`d`), or return to the picker (`Esc`).
3. **Comment Editor Mode**: Focus a dedicated multi-line comment buffer anchored to `cursor_line` in the active artifact. Pressing `Esc` commits the buffer via `ArtifactReviewController.upsert_comment(...)` and returns to Detail Viewer Mode; `ctrl+c` cancels without saving.

---

## Multi-Line Comment Editor Buffer (`src/ez_finisher/ui/comment_buffer.py`)

Manages the inline comment editing buffer, pre-populating existing feedback if the current line already has a comment and persisting changes cleanly back into `ReviewSessionState`.

```python
from __future__ import annotations

from dataclasses import dataclass
from prompt_toolkit.buffer import Buffer
from prompt_toolkit.document import Document

from ..models import ArtifactItem
from ..state import ArtifactReviewController


@dataclass
class CommentEditorSession:
    """Tracks active inline comment editing state anchored to a specific line."""

    artifact_id: str
    line_number: int
    buffer: Buffer
    is_open: bool = False

    def open_for_line(self, item: ArtifactItem, line_number: int) -> None:
        self.artifact_id = item.artifact_id
        self.line_number = max(1, line_number)
        existing = next(
            (c.body for c in item.comments if c.line_number == self.line_number),
            "",
        )
        self.buffer.document = Document(text=existing, cursor_position=len(existing))
        self.is_open = True

    def commit(self, controller: ArtifactReviewController) -> bool:
        text = self.buffer.text.strip()
        self.is_open = False
        self.buffer.reset()
        if not text:
            return controller.delete_comment(self.artifact_id, self.line_number)
        saved = controller.upsert_comment(self.artifact_id, self.line_number, text)
        return saved is not None

    def cancel(self) -> None:
        self.is_open = False
        self.buffer.reset()


def create_comment_buffer() -> Buffer:
    return Buffer(multiline=True, name="line_comment_buffer")

```

---

## Filesystem & Agent Artifact Watcher (`src/ez_finisher/watcher.py`)

Loads artifacts from a workspace or agent staging directory, synthesizes unified-style diffs when prior versions exist, and detects newly generated Markdown plans, code edits, or media assets.

```python
from __future__ import annotations

import difflib
from pathlib import Path

from .models import ArtifactItem, ArtifactKind, ReviewSessionState
from .renderers.media_drawer import is_media_file


def infer_artifact_kind(path: Path) -> ArtifactKind:
    if is_media_file(str(path)):
        return ArtifactKind.MEDIA
    if path.suffix.lower() == ".md" and any(
        token in path.stem.lower()
        for token in ("plan", "notes", "report", "guide", "architecture", "overview", "spec")
    ):
        return ArtifactKind.PLAN_MARKDOWN
    return ArtifactKind.CODE


def build_proposed_diff(relative_path: str, old_text: str, new_text: str, is_new_file: bool) -> str:
    if is_new_file:
        added = "\n".join(f"+{line}" for line in new_text.splitlines())
        return f"--- /dev/null\n+++ b/{relative_path}\n@@ -0,0 +1,{len(new_text.splitlines())} @@\n{added}"
    diff_lines = difflib.unified_diff(
        old_text.splitlines(),
        new_text.splitlines(),
        fromfile=f"a/{relative_path}",
        tofile=f"b/{relative_path}",
        lineterm="",
    )
    rendered = "\n".join(diff_lines)
    return rendered or f"(no textual diff in {relative_path})"


def load_workspace_artifacts(
    workspace_root: Path,
    staged_dir: Path | None = None,
    session_id: str = "session-local-review",
) -> ReviewSessionState:
    root = workspace_root.resolve()
    source_root = (staged_dir or root).resolve()
    items: list[ArtifactItem] = []

    if source_root.exists():
        candidates = sorted(
            p for p in source_root.rglob("*") if p.is_file() and ".git" not in p.parts and "__pycache__" not in p.parts
        )
        for idx, file_path in enumerate(candidates[:30], start=1):
            rel = file_path.relative_to(source_root).as_posix()
            kind = infer_artifact_kind(file_path)
            target_existing = root / rel
            is_new = not target_existing.exists()

            if kind == ArtifactKind.MEDIA:
                items.append(
                    ArtifactItem(
                        artifact_id=f"art-{idx:02d}",
                        relative_path=rel,
                        kind=kind,
                        is_new_file=is_new,
                        content=f"[Media asset at {file_path}]",
                    )
                )
                continue

            new_text = file_path.read_text(encoding="utf-8", errors="replace")
            old_text = (
                target_existing.read_text(encoding="utf-8", errors="replace")
                if not is_new and target_existing.is_file()
                else ""
            )
            diff_text = build_proposed_diff(rel, old_text, new_text, is_new)
            items.append(
                ArtifactItem(
                    artifact_id=f"art-{idx:02d}",
                    relative_path=rel,
                    kind=kind,
                    is_new_file=is_new,
                    content=new_text,
                    proposed_diff=diff_text,
                )
            )

    return ReviewSessionState(session_id=session_id, workspace_root=root, items=items)

```

---

## Interactive TUI Controller (`src/ez_finisher/ui/app_loop.py`)

Implements the complete `prompt_toolkit` event loop with mode switching (`picker`, `detail`, `comment`), inline 12-line previews (`p`), collapsible `Media` drawer navigation, Mermaid diagram mode rendering (`m`), zoom scaling (`ctrl+=` / `ctrl+-`), gutter toggle (`l`), comment creation/deletion (`c` / `d`), and `Esc` submission.

```python
from __future__ import annotations

from dataclasses import dataclass, field
from enum import Enum
from pathlib import Path
from typing import Callable

from prompt_toolkit.application import Application
from prompt_toolkit.filters import Condition
from prompt_toolkit.formatted_text import ANSI, FormattedText
from prompt_toolkit.key_binding import KeyBindings
from prompt_toolkit.layout import HSplit, Layout, Window
from prompt_toolkit.layout.controls import BufferControl, FormattedTextControl
from prompt_toolkit.styles import Style

from ..models import ArtifactItem, ArtifactKind, ReviewSessionState, ReviewStatus
from ..renderers.diff_viewer import build_quick_preview, format_detail_lines
from ..renderers.media_drawer import open_in_native_viewer
from ..renderers.mermaid_renderer import extract_mermaid_blocks, render_mermaid_diagram
from ..state import ArtifactReviewController
from .comment_buffer import CommentEditorSession, create_comment_buffer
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
    controller: ArtifactReviewController = field(init=False)
    mode: UIMode = UIMode.PICKER
    selected_row_idx: int = 0
    focused_action_idx: int = 0
    preview_open_ids: set[str] = field(default_factory=set)
    active_artifact: ArtifactItem | None = None
    cursor_line: int = 1
    scroll_offset: int = 0
    status_banner: str = ""
    comment_session: CommentEditorSession = field(init=False)
    on_submit: Callable[[ReviewSessionState], None] | None = None

    def __post_init__(self) -> None:
        self.controller = ArtifactReviewController(self.state)
        self.comment_session = CommentEditorSession(
            artifact_id="",
            line_number=1,
            buffer=create_comment_buffer(),
        )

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
        self.mode = UIMode.DETAIL
        self.status_banner = f"Opened {item.relative_path}"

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

        lines.append((
            "class:footer",
            "\nKeyboard: ↑/↓ or j/k Navigate · h/l Action · p Preview · y/n Approve/reject · Shift+A/R Bulk · Enter Run · Esc Submit\n",
        ))
        return FormattedText(lines)

    def _render_detail_text(self) -> FormattedText:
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
            rendered_diagram = render_mermaid_diagram(
                blocks[0],
                mode=self.state.mermaid_mode,
                zoom_percent=self.state.zoom_percent,
            )
            out.append(("class:diagram", rendered_diagram + "\n"))

        if self.status_banner:
            out.append(("class:banner", f"\n{self.status_banner}\n"))

        out.append((
            "class:footer",
            "\n↑/↓ or j/k scroll · pgup/pgdown page · g/Shift+G top/bottom · c comment · d del comment · m mermaid · ctrl+=/ctrl+- zoom · l gutter · esc back\n",
        ))
        return FormattedText(out)

    def _build_keybindings(self, app: Application) -> KeyBindings:
        kb = KeyBindings()
        is_picker = Condition(lambda: self.mode == UIMode.PICKER)
        is_detail = Condition(lambda: self.mode == UIMode.DETAIL)
        is_comment = Condition(lambda: self.mode == UIMode.COMMENT)

        # --- Picker bindings ---
        @kb.add("up", filter=is_picker)
        @kb.add("k", filter=is_picker)
        def _picker_up(event) -> None:
            entries = self._build_picker_entries()
            if entries:
                self.selected_row_idx = (self.selected_row_idx - 1) % len(entries)

        @kb.add("down", filter=is_picker)
        @kb.add("j", filter=is_picker)
        def _picker_down(event) -> None:
            entries = self._build_picker_entries()
            if entries:
                self.selected_row_idx = (self.selected_row_idx + 1) % len(entries)

        @kb.add("left", filter=is_picker)
        @kb.add("h", filter=is_picker)
        def _action_left(event) -> None:
            self.focused_action_idx = (self.focused_action_idx - 1) % len(INLINE_ACTIONS)

        @kb.add("right", filter=is_picker)
        @kb.add("l", filter=is_picker)
        def _action_right(event) -> None:
            self.focused_action_idx = (self.focused_action_idx + 1) % len(INLINE_ACTIONS)

        @kb.add("p", filter=is_picker)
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

        @kb.add("y", filter=is_picker)
        def _approve_one(event) -> None:
            entry = self._current_entry()
            if entry and entry.artifact and entry.artifact.is_actionable:
                self.controller.set_status(entry.artifact.artifact_id, ReviewStatus.APPROVED)
                self.status_banner = f"Approved {entry.artifact.relative_path}"

        @kb.add("n", filter=is_picker)
        def _reject_one(event) -> None:
            entry = self._current_entry()
            if entry and entry.artifact and entry.artifact.is_actionable:
                self.controller.set_status(entry.artifact.artifact_id, ReviewStatus.REJECTED)
                self.status_banner = f"Rejected {entry.artifact.relative_path}"

        @kb.add("A", filter=is_picker)
        def _approve_all(event) -> None:
            count = self.controller.approve_all_pending()
            self.status_banner = f"Bulk-approved {count} pending artifact(s)"

        @kb.add("R", filter=is_picker)
        def _reject_all(event) -> None:
            count = self.controller.reject_all_pending()
            self.status_banner = f"Bulk-rejected {count} pending artifact(s)"

        @kb.add("enter", filter=is_picker)
        def _picker_enter(event) -> None:
            self._execute_picker_action()

        @kb.add("escape", filter=is_picker)
        def _picker_escape(event) -> None:
            if self.on_submit:
                self.on_submit(self.state)
            app.exit(result=self.state)

        # --- Detail viewer bindings ---
        @kb.add("up", filter=is_detail)
        @kb.add("k", filter=is_detail)
        def _detail_up(event) -> None:
            self.cursor_line = max(1, self.cursor_line - 1)
            if self.cursor_line <= self.scroll_offset:
                self.scroll_offset = max(0, self.cursor_line - 1)

        @kb.add("down", filter=is_detail)
        @kb.add("j", filter=is_detail)
        def _detail_down(event) -> None:
            total = max(1, len((self.active_artifact.content if self.active_artifact else "").splitlines()))
            self.cursor_line = min(total, self.cursor_line + 1)
            if self.cursor_line > self.scroll_offset + 24:
                self.scroll_offset = min(max(0, total - 24), self.cursor_line - 24)

        @kb.add("pageup", filter=is_detail)
        def _detail_page_up(event) -> None:
            self.scroll_offset = max(0, self.scroll_offset - 20)
            self.cursor_line = max(1, self.cursor_line - 20)

        @kb.add("pagedown", filter=is_detail)
        def _detail_page_down(event) -> None:
            total = max(1, len((self.active_artifact.content if self.active_artifact else "").splitlines()))
            self.scroll_offset = min(max(0, total - 24), self.scroll_offset + 20)
            self.cursor_line = min(total, self.cursor_line + 20)

        @kb.add("g", filter=is_detail)
        def _detail_top(event) -> None:
            self.cursor_line = 1
            self.scroll_offset = 0

        @kb.add("G", filter=is_detail)
        def _detail_bottom(event) -> None:
            total = max(1, len((self.active_artifact.content if self.active_artifact else "").splitlines()))
            self.cursor_line = total
            self.scroll_offset = max(0, total - 24)

        @kb.add("l", filter=is_detail)
        def _toggle_gutter(event) -> None:
            self.state.show_line_gutter = not self.state.show_line_gutter
            self.status_banner = f"Line gutter {'enabled' if self.state.show_line_gutter else 'hidden'}"

        @kb.add("m", filter=is_detail)
        def _cycle_mermaid(event) -> None:
            mode = self.controller.cycle_mermaid_mode()
            self.status_banner = f"Mermaid render mode: {mode.value}"

        @kb.add("c-=", filter=is_detail)
        def _zoom_in(event) -> None:
            z = self.controller.adjust_zoom(+15)
            self.status_banner = f"Zoom: {z}%"

        @kb.add("c--", filter=is_detail)
        def _zoom_out(event) -> None:
            z = self.controller.adjust_zoom(-15)
            self.status_banner = f"Zoom: {z}%"

        @kb.add("c", filter=is_detail)
        def _open_comment_editor(event) -> None:
            if self.active_artifact:
                self.comment_session.open_for_line(self.active_artifact, self.cursor_line)
                self.mode = UIMode.COMMENT
                app.layout.focus(self.comment_session.buffer)

        @kb.add("d", filter=is_detail)
        def _delete_comment(event) -> None:
            if self.active_artifact and self.controller.delete_comment(
                self.active_artifact.artifact_id, self.cursor_line
            ):
                self.status_banner = f"Deleted comment on line {self.cursor_line}"

        @kb.add("escape", filter=is_detail)
        def _detail_escape(event) -> None:
            self.mode = UIMode.PICKER
            self.status_banner = "Returned to artifact picker"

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

        app_holder: list[Application] = []
        kb = self._build_keybindings_placeholder()

        def _build_keybindings_placeholder() -> KeyBindings:
            # Populated once app instance exists below
            return KeyBindings()

        application = Application(
            layout=Layout(root_container),
            key_bindings=KeyBindings(),
            style=style,
            full_screen=True,
        )
        app_holder.append(application)
        application.key_bindings = self._build_keybindings(application)
        del _build_keybindings_placeholder, kb

        result = application.run()
        return result or self.state

```

---

## Wiring the CLI (`src/ez_finisher/cli.py`)

Update `main()` so running `ez-finisher` launches the interactive `prompt_toolkit` TUI by default, while `--non-interactive` prints a snapshot and `--export <path>` writes the serialized decisions JSON on `Esc` or completion.

```python
from __future__ import annotations

import argparse
from pathlib import Path

from .models import ArtifactItem, ArtifactKind, ReviewSessionState
from .state import ArtifactReviewController
from .ui.app_loop import InteractiveReviewApp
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
parser = argparse.ArgumentParser(prog="ez-finisher", description="Interactive artifact review TUI")
parser.add_argument("--workspace", type=Path, default=Path("."), help="Target repository workspace path")
parser.add_argument("--staged", type=Path, default=None, help="Optional directory containing staged agent artifacts")
parser.add_argument("--export", type=Path, default=None, help="Optional path to write JSON review decisions")
parser.add_argument("--non-interactive", action="store_true", help="Print picker summary without starting TUI")
args = parser.parse_args()

```
resolved_workspace = args.workspace.resolve()
state = (
    load_workspace_artifacts(resolved_workspace, staged_dir=args.staged)
    if args.staged is not None
    else build_default_session(resolved_workspace)
)
controller = ArtifactReviewController(state)

if args.non_interactive:
    print(render_picker_header(state))
    for item in state.actionable_items():
        print(f"  [{item.status.value}] {item.relative_path}")
    if args.export:
        controller.export_payload(args.export)
    return

def _on_submit(final_state: ReviewSessionState) -> None:
    if args.export:
        ArtifactReviewController(final_state).export_payload(args.export)

tui = InteractiveReviewApp(state=state, on_submit=_on_submit)
final_state = tui.run()
if args.export:
    ArtifactReviewController(final_state).export_payload(args.export)
    print(f"Exported review state to {args.export}")

```

if **name** == "**main**":
main()

```

---

## Event Loop & Comment Buffer Tests (`tests/test_event_loop.py`)

```python
from pathlib import Path

from ez_finisher.cli import build_default_session
from ez_finisher.models import ReviewStatus
from ez_finisher.ui.app_loop import InteractiveReviewApp, UIMode


def test_picker_to_detail_and_comment_lifecycle() -> None:
    state = build_default_session(Path("."))
    app = InteractiveReviewApp(state=state)

    # Toggle 12-line preview on first artifact
    app.preview_open_ids.add(state.items[0].artifact_id)
    rendered_picker = app._render_picker_text()
    joined = "".join(text for _, text in rendered_picker)
    assert "Release Notes v2.0.0" in joined

    # Open detail view for data_processor.py (index 2)
    target = state.items[2]
    app._open_detail(target)
    assert app.mode == UIMode.DETAIL
    app.cursor_line = 3

    # Open comment editor, add comment, commit via Esc equivalent
    app.comment_session.open_for_line(target, app.cursor_line)
    app.comment_session.buffer.text = "Enforce max batch size of 500 records."
    assert app.comment_session.commit(app.controller) is True
    assert len(target.comments) == 1
    assert target.comments[0].line_number == 3

    # Approve artifact and verify state
    app.controller.set_status(target.artifact_id, ReviewStatus.APPROVED)
    assert target.status == ReviewStatus.APPROVED

```
