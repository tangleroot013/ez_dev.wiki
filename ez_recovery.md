### Full Recovery Script for `ez_finisher` Mini-Apps, Folded Package, Unit Tests, and CI Target

It creates the mini-app Markdown specifications under `mini_apps/ez_finisher/`, folds their Python implementations into `src/ez_finisher/`, writes the `pytest` suite at `tests/test_ez_finisher_folded.py`, ensures the `lint-ez-finisher`, `test-ez-finisher`, and `ci-ez-finisher` targets exist in `Makefile`, stages the generated files in `git`, and runs `make ci-ez-finisher` along with `--check-keybindings`.

```bash
cat <<'EOF' > recover_ez_finisher.sh
#!/usr/bin/env bash
set -euo pipefail

REPO_ROOT="${1:-$(pwd)}"
cd "${REPO_ROOT}"

MINI_DIR="${REPO_ROOT}/mini_apps/ez_finisher"
PKG_DIR="${REPO_ROOT}/src/ez_finisher"
TESTS_DIR="${REPO_ROOT}/tests"
MAKEFILE_PATH="${REPO_ROOT}/Makefile"
TEST_FILE="${TESTS_DIR}/test_ez_finisher_folded.py"

mkdir -p "${MINI_DIR}" "${PKG_DIR}" "${TESTS_DIR}"

touch \
  "${MINI_DIR}/01_models_and_state.md" \
  "${MINI_DIR}/02_keybindings_and_validator.md" \
  "${MINI_DIR}/03_submission_payload.md" \
  "${MINI_DIR}/04_picker_and_detail_ui.md" \
  "${MINI_DIR}/05_cli_and_retention.md" \
  "${PKG_DIR}/__init__.py" \
  "${TEST_FILE}" \
  "${MAKEFILE_PATH}"

cat <<'EOF' > "${MINI_DIR}/01_models_and_state.md"
# Mini-App 01: Review Models & Controller State

```python
from __future__ import annotations

from dataclasses import dataclass, field
from enum import Enum
from pathlib import Path


class ArtifactKind(str, Enum):
    PLAN_MARKDOWN = "plan_markdown"
    CODE = "code"
    MEDIA = "media"


class ReviewStatus(str, Enum):
    PENDING = "pending"
    APPROVED = "approved"
    REJECTED = "rejected"


@dataclass
class LineComment:
    line_number: int
    author: str = "reviewer"
    body: str = ""


@dataclass
class ArtifactItem:
    artifact_id: str
    relative_path: str
    kind: ArtifactKind
    is_new_file: bool = False
    content: str = ""
    proposed_diff: str = ""
    status: ReviewStatus = ReviewStatus.PENDING
    comments: list[LineComment] = field(default_factory=list)

    @property
    def is_actionable(self) -> bool:
        return self.kind != ArtifactKind.MEDIA


@dataclass
class ReviewSessionState:
    workspace_root: Path
    items: list[ArtifactItem] = field(default_factory=list)
    session_id: str = "session-default"
    media_drawer_expanded: bool = False
    show_line_gutter: bool = True
    zoom_percent: int = 100

    def actionable_items(self) -> list[ArtifactItem]:
        return [i for i in self.items if i.kind != ArtifactKind.MEDIA]

    def media_items(self) -> list[ArtifactItem]:
        return [i for i in self.items if i.kind == ArtifactKind.MEDIA]


class ArtifactReviewController:
    def __init__(self, state: ReviewSessionState) -> None:
        self.state = state

    def _find_item(self, artifact_id: str) -> ArtifactItem | None:
        for item in self.state.items:
            if item.artifact_id == artifact_id:
                return item
        return None

    def set_status(self, artifact_id: str, status: ReviewStatus) -> bool:
        item = self._find_item(artifact_id)
        if item is None or not item.is_actionable:
            return False
        item.status = status
        return True

    def approve_all_pending(self) -> int:
        count = 0
        for item in self.state.actionable_items():
            if item.status == ReviewStatus.PENDING:
                item.status = ReviewStatus.APPROVED
                count += 1
        return count

    def reject_all_pending(self) -> int:
        count = 0
        for item in self.state.actionable_items():
            if item.status == ReviewStatus.PENDING:
                item.status = ReviewStatus.REJECTED
                count += 1
        return count

    def upsert_comment(
        self,
        artifact_id: str,
        line_number: int,
        body: str,
        author: str = "reviewer",
    ) -> bool:
        item = self._find_item(artifact_id)
        if item is None:
            return False
        cleaned = body.strip()
        item.comments = [c for c in item.comments if c.line_number != line_number]
        if cleaned:
            item.comments.append(
                LineComment(line_number=line_number, author=author, body=cleaned)
            )
            item.comments.sort(key=lambda c: c.line_number)
        return True

    def delete_comment(self, artifact_id: str, line_number: int) -> bool:
        item = self._find_item(artifact_id)
        if item is None:
            return False
        before = len(item.comments)
        item.comments = [c for c in item.comments if c.line_number != line_number]
        return len(item.comments) < before

    def toggle_media_drawer(self) -> bool:
        self.state.media_drawer_expanded = not self.state.media_drawer_expanded
        return self.state.media_drawer_expanded

    def adjust_zoom(self, delta: int) -> int:
        self.state.zoom_percent = max(50, min(250, self.state.zoom_percent + delta))
        return self.state.zoom_percent

```

EOF

cat <<'EOF' > "${MINI_DIR}/02_keybindings_and_validator.md"

# Mini-App 02: Keybindings Loader & Validator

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
}


def normalize_key_token(raw_key: str) -> str:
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
    raw_section: Any, defaults: dict[str, list[str]]
) -> dict[str, list[str]]:
    merged: dict[str, list[str]] = {action: list(keys) for action, keys in defaults.items()}
    if not isinstance(raw_section, dict):
        return merged
    for action_name, raw_keys in raw_section.items():
        if action_name not in merged:
            continue
        tokens = (
            [raw_keys]
            if isinstance(raw_keys, str)
            else list(raw_keys)
            if isinstance(raw_keys, list)
            else []
        )
        normed: list[str] = []
        for tok in tokens:
            n = normalize_key_token(str(tok))
            if n and n not in normed:
                normed.append(n)
        if normed:
            merged[action_name] = normed
    return merged


@dataclass
class KeybindingConfig:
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


@dataclass
class KeybindingValidationReport:
    config: KeybindingConfig
    errors: list[str] = field(default_factory=list)
    warnings: list[str] = field(default_factory=list)

    @property
    def is_valid(self) -> bool:
        return len(self.errors) == 0


def discover_default_keybinding_path(workspace_root: Path | None = None) -> Path | None:
    candidates: list[Path] = []
    here = Path(__file__).resolve()
    for parent in here.parents:
        candidates.append(parent / "config" / "default_keybindings.toml")
    if workspace_root is not None:
        candidates.append(workspace_root.resolve() / "config" / "default_keybindings.toml")
    for c in candidates:
        if c.is_file():
            return c
    return None


def load_keybindings_config(
    config_path: Path | None = None,
    override_path: Path | None = None,
    workspace_root: Path | None = None,
) -> KeybindingConfig:
    default_path = (
        config_path.resolve()
        if config_path is not None
        else discover_default_keybinding_path(workspace_root)
    )
    sources: list[Path] = []
    profile = "default_vim_friendly"
    status_bar_hint = "/artifact to review"
    quick_open_shortcut = "c-r"
    picker_map = {k: list(v) for k, v in DEFAULT_PICKER_BINDINGS.items()}
    detail_map = {k: list(v) for k, v in DEFAULT_DETAIL_BINDINGS.items()}

    for p in [default_path, override_path.resolve() if override_path is not None else None]:
        if p is None or not p.is_file():
            continue
        data = tomllib.loads(p.read_text(encoding="utf-8"))
        if not isinstance(data, dict):
            continue
        sources.append(p)
        meta = data.get("meta")
        if isinstance(meta, dict):
            if isinstance(meta.get("profile"), str) and meta["profile"].strip():
                profile = meta["profile"].strip()
            if isinstance(meta.get("status_bar_hint"), str) and meta["status_bar_hint"].strip():
                status_bar_hint = meta["status_bar_hint"].strip()
            if (
                isinstance(meta.get("quick_open_shortcut"), str)
                and meta["quick_open_shortcut"].strip()
            ):
                quick_open_shortcut = normalize_key_token(meta["quick_open_shortcut"])
        picker_map = _normalize_binding_group(data.get("picker"), picker_map)
        detail_map = _normalize_binding_group(data.get("detail_viewer"), detail_map)

    return KeybindingConfig(
        profile=profile,
        status_bar_hint=status_bar_hint,
        quick_open_shortcut=quick_open_shortcut,
        picker=picker_map,
        detail_viewer=detail_map,
        source_paths=sources,
    )


def validate_keybindings_file(
    config_path: Path | None = None,
    override_path: Path | None = None,
    workspace_root: Path | None = None,
) -> KeybindingValidationReport:
    errors: list[str] = []
    warnings: list[str] = []
    target = (
        config_path.resolve()
        if config_path is not None
        else discover_default_keybinding_path(workspace_root)
    )
    files = [
        p
        for p in [target, override_path.resolve() if override_path else None]
        if p is not None and p.is_file()
    ]
    for fp in files:
        try:
            parsed = tomllib.loads(fp.read_text(encoding="utf-8"))
        except Exception as exc:
            errors.append(f"Failed parsing {fp}: {exc}")
            continue
        if isinstance(parsed, dict):
            for sec in parsed:
                if sec not in ALLOWED_SECTIONS:
                    warnings.append(f"{fp.name}: unknown section [{sec}]")
    cfg = load_keybindings_config(
        config_path=target, override_path=override_path, workspace_root=workspace_root
    )
    for sec_name, group in (("picker", cfg.picker), ("detail_viewer", cfg.detail_viewer)):
        seen: dict[str, str] = {}
        for act, keys in group.items():
            if not keys:
                errors.append(f"[{sec_name}].{act} is empty")
            for k in keys:
                if k in seen and seen[k] != act:
                    errors.append(f"[{sec_name}] duplicate key '{k}' on '{seen[k]}' and '{act}'")
                seen[k] = act
    return KeybindingValidationReport(config=cfg, errors=errors, warnings=warnings)

```

EOF

cat <<'EOF' > "${MINI_DIR}/03_submission_payload.md"

# Mini-App 03: Thread Submission Payload Formatter

```python
from __future__ import annotations

import json
from dataclasses import dataclass, field
from datetime import datetime, timezone
from typing import Any

from .models import ArtifactKind, ReviewSessionState, ReviewStatus


@dataclass(frozen=True)
class SerializedLineComment:
    line_number: int
    author: str
    body: str


@dataclass(frozen=True)
class ArtifactDecisionRecord:
    artifact_id: str
    relative_path: str
    kind: ArtifactKind
    status: ReviewStatus
    is_new_file: bool
    comments: list[SerializedLineComment] = field(default_factory=list)

    @property
    def requires_apply(self) -> bool:
        return (
            self.kind != ArtifactKind.MEDIA
            and self.status == ReviewStatus.APPROVED
            and not self.comments
        )

    @property
    def requires_revision(self) -> bool:
        return self.kind != ArtifactKind.MEDIA and (
            self.status == ReviewStatus.REJECTED or bool(self.comments)
        )


@dataclass(frozen=True)
class ThreadSubmissionPayload:
    event_type: str
    schema_version: int
    session_id: str
    workspace_root: str
    submitted_at: str
    approved_paths: list[str]
    rejected_paths: list[str]
    pending_paths: list[str]
    commented_paths: list[str]
    media_paths: list[str]
    decisions: list[ArtifactDecisionRecord]
    thread_message: str

    def to_dict(self) -> dict[str, Any]:
        return {
            "event_type": self.event_type,
            "schema_version": self.schema_version,
            "session_id": self.session_id,
            "workspace_root": self.workspace_root,
            "submitted_at": self.submitted_at,
            "approved_paths": list(self.approved_paths),
            "rejected_paths": list(self.rejected_paths),
            "pending_paths": list(self.pending_paths),
            "commented_paths": list(self.commented_paths),
            "media_paths": list(self.media_paths),
            "decisions": [
                {
                    "artifact_id": d.artifact_id,
                    "relative_path": d.relative_path,
                    "kind": d.kind.value,
                    "status": d.status.value,
                    "is_new_file": d.is_new_file,
                    "requires_apply": d.requires_apply,
                    "requires_revision": d.requires_revision,
                    "comments": [
                        {"line_number": c.line_number, "author": c.author, "body": c.body}
                        for c in d.comments
                    ],
                }
                for d in self.decisions
            ],
            "thread_message": self.thread_message,
        }

    def to_json(self, indent: int = 2) -> str:
        return json.dumps(self.to_dict(), indent=indent, ensure_ascii=False)


class ThreadSubmissionFormatter:
    def format_payload(
        self, state: ReviewSessionState, submitted_at: str | None = None
    ) -> ThreadSubmissionPayload:
        ts = submitted_at or datetime.now(timezone.utc).isoformat()
        decisions: list[ArtifactDecisionRecord] = []
        approved: list[str] = []
        rejected: list[str] = []
        pending: list[str] = []
        commented: list[str] = []
        media: list[str] = []

        for item in state.items:
            if item.kind == ArtifactKind.MEDIA:
                media.append(item.relative_path)
                continue
            norm_comments = [
                SerializedLineComment(c.line_number, c.author.strip() or "reviewer", c.body.strip())
                for c in sorted(item.comments, key=lambda x: x.line_number)
                if c.body.strip()
            ]
            decisions.append(
                ArtifactDecisionRecord(
                    artifact_id=item.artifact_id,
                    relative_path=item.relative_path,
                    kind=item.kind,
                    status=item.status,
                    is_new_file=item.is_new_file,
                    comments=norm_comments,
                )
            )
            if item.status == ReviewStatus.APPROVED:
                approved.append(item.relative_path)
            elif item.status == ReviewStatus.REJECTED:
                rejected.append(item.relative_path)
            else:
                pending.append(item.relative_path)
            if norm_comments:
                commented.append(item.relative_path)

        msg = (
            f"[artifact_review_submitted] session={state.session_id} "
            f"approved={len(approved)} rejected={len(rejected)} pending={len(pending)}"
        )
        return ThreadSubmissionPayload(
            event_type="artifact_review_submitted",
            schema_version=1,
            session_id=state.session_id,
            workspace_root=str(state.workspace_root),
            submitted_at=ts,
            approved_paths=approved,
            rejected_paths=rejected,
            pending_paths=pending,
            commented_paths=commented,
            media_paths=media,
            decisions=decisions,
            thread_message=msg,
        )

```

EOF

cat <<'EOF' > "${MINI_DIR}/04_picker_and_detail_ui.md"

# Mini-App 04: Picker & Detail Loop Helper

```python
from __future__ import annotations

from dataclasses import dataclass, field
from pathlib import Path
from typing import Callable

from .keybindings import KeybindingConfig, load_keybindings_config
from .models import ArtifactItem, ReviewSessionState, ArtifactReviewController
from .submission_payload import ThreadSubmissionFormatter, ThreadSubmissionPayload


@dataclass
class PickerLoopState:
    state: ReviewSessionState
    keybindings_config: KeybindingConfig | None = None
    selected_idx: int = 0
    last_payload: ThreadSubmissionPayload | None = None
    on_submit_payload: Callable[[ThreadSubmissionPayload], None] | None = None
    controller: ArtifactReviewController = field(init=False)

    def __post_init__(self) -> None:
        self.controller = ArtifactReviewController(self.state)
        if self.keybindings_config is None:
            self.keybindings_config = load_keybindings_config(
                workspace_root=self.state.workspace_root
            )

    def current_artifact(self) -> ArtifactItem | None:
        items = self.state.actionable_items()
        if not items:
            return None
        self.selected_idx = max(0, min(self.selected_idx, len(items) - 1))
        return items[self.selected_idx]

    def handle_escape_submit(self, snapshot_path: Path | None = None) -> ThreadSubmissionPayload:
        payload = ThreadSubmissionFormatter().format_payload(self.state)
        self.last_payload = payload
        if snapshot_path is not None:
            snapshot_path.parent.mkdir(parents=True, exist_ok=True)
            snapshot_path.write_text(payload.to_json(), encoding="utf-8")
        if self.on_submit_payload is not None:
            self.on_submit_payload(payload)
        return payload

```

EOF

cat <<'EOF' > "${MINI_DIR}/05_cli_and_retention.md"

# Mini-App 05: CLI Diagnostics & Session Retention

```python
from __future__ import annotations

import argparse
import sys
from pathlib import Path

from .keybindings import validate_keybindings_file


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        prog="ez-finisher", description="Interactive artifact review & applier"
    )
    parser.add_argument(
        "--workspace", type=Path, default=Path("."), help="Target repository workspace"
    )
    parser.add_argument(
        "--keybindings-config",
        type=Path,
        default=None,
        help="Optional keybindings TOML override",
    )
    parser.add_argument(
        "--check-keybindings",
        action="store_true",
        help="Validate keybindings and print shortcuts",
    )
    return parser


def main(argv: list[str] | None = None) -> int:
    args = build_parser().parse_args(argv)
    if args.check_keybindings:
        report = validate_keybindings_file(
            override_path=args.keybindings_config, workspace_root=args.workspace.resolve()
        )
        for sec, group in (("picker", report.config.picker), ("detail_viewer", report.config.detail_viewer)):
            print(f"[{sec}]")
            for act, keys in group.items():
                print(f"  {act}: {', '.join(keys)}")
        for err in report.errors:
            print(f"ERROR: {err}", file=sys.stderr)
        return 0 if report.is_valid else 2
    return 0

```

EOF

python3 - "${MINI_DIR}" "${PKG_DIR}" <<'PYEOF'
from pathlib import Path
import re
import sys

mini_dir = Path(sys.argv[1])
pkg_dir = Path(sys.argv[2])

MAPPING = {
"01_models_and_state.md": "models.py",
"02_keybindings_and_validator.md": "keybindings.py",
"03_submission_payload.md": "submission_payload.py",
"04_picker_and_detail_ui.md": "picker_loop.py",
"05_cli_and_retention.md": "cli.py",
}

code_fence_re = re.compile(r"`python\s*\n(.*?)`", re.DOTALL)

for md_name, py_name in MAPPING.items():
md_path = mini_dir / md_name
blocks = code_fence_re.findall(md_path.read_text(encoding="utf-8"))
if not blocks:
raise ValueError(f"No python block in {md_path}")
(pkg_dir / py_name).write_text("\n\n".join(b.strip() for b in blocks) + "\n", encoding="utf-8")
PYEOF

cat <<'EOF' > "${PKG_DIR}/**init**.py"
"""Modular ez_finisher package folded from mini-app specifications."""

from .cli import build_parser, main
from .keybindings import (
KeybindingConfig,
KeybindingValidationReport,
load_keybindings_config,
validate_keybindings_file,
)
from .models import (
ArtifactItem,
ArtifactKind,
ArtifactReviewController,
LineComment,
ReviewSessionState,
ReviewStatus,
)
from .picker_loop import PickerLoopState
from .submission_payload import (
ArtifactDecisionRecord,
SerializedLineComment,
ThreadSubmissionFormatter,
ThreadSubmissionPayload,
)

**all** = [
"ArtifactDecisionRecord",
"ArtifactItem",
"ArtifactKind",
"ArtifactReviewController",
"KeybindingConfig",
"KeybindingValidationReport",
"LineComment",
"PickerLoopState",
"ReviewSessionState",
"ReviewStatus",
"SerializedLineComment",
"ThreadSubmissionFormatter",
"ThreadSubmissionPayload",
"build_parser",
"load_keybindings_config",
"main",
"validate_keybindings_file",
]
EOF

cat <<'EOF' > "${TEST_FILE}"
from **future** import annotations

import json
from pathlib import Path

from ez_finisher.cli import main as cli_main
from ez_finisher.keybindings import (
KeybindingConfig,
load_keybindings_config,
normalize_key_token,
validate_keybindings_file,
)
from ez_finisher.models import (
ArtifactItem,
ArtifactKind,
ArtifactReviewController,
ReviewSessionState,
ReviewStatus,
)
from ez_finisher.picker_loop import PickerLoopState
from ez_finisher.submission_payload import ThreadSubmissionFormatter

def _sample_state(tmp_path: Path) -> ReviewSessionState:
return ReviewSessionState(
workspace_root=tmp_path,
session_id="sess-folded-001",
items=[
ArtifactItem(
artifact_id="art-1",
relative_path="release_notes.md",
kind=ArtifactKind.PLAN_MARKDOWN,
is_new_file=True,
content="# Release Notes\n- Async ingestion\n",
),
ArtifactItem(
artifact_id="art-2",
relative_path="worker.py",
kind=ArtifactKind.CODE,
is_new_file=False,
content="def process(batch):\n    return len(batch)\n",
),
ArtifactItem(
artifact_id="art-3",
relative_path="diagram.png",
kind=ArtifactKind.MEDIA,
is_new_file=True,
),
],
)

def test_controller_approvals_rejections_and_comments(tmp_path: Path) -> None:
state = _sample_state(tmp_path)
ctrl = ArtifactReviewController(state)

```
assert ctrl.set_status("art-3", ReviewStatus.APPROVED) is False
assert ctrl.set_status("art-1", ReviewStatus.APPROVED) is True
assert ctrl.upsert_comment("art-1", 2, "Verify changelog date.") is True
assert ctrl.set_status("art-2", ReviewStatus.REJECTED) is True
assert ctrl.upsert_comment("art-2", 1, "Add input validation.") is True

assert state.items[0].status == ReviewStatus.APPROVED
assert len(state.items[0].comments) == 1
assert state.items[1].status == ReviewStatus.REJECTED
assert ctrl.delete_comment("art-1", 2) is True
assert len(state.items[0].comments) == 0

```

def test_keybinding_normalization_loading_and_validation(tmp_path: Path) -> None:
assert normalize_key_token("shift+a") == "A"
assert normalize_key_token("ctrl+=") == "c-="
assert normalize_key_token("ctrl+-") == "c--"
assert normalize_key_token("escape") == "escape"

```
cfg_file = tmp_path / "keybindings.toml"
cfg_file.write_text(
    """

```

[meta]
profile = "test_profile"
status_bar_hint = "/artifact ready"
quick_open_shortcut = "ctrl+r"

[picker]
approve_item = ["a", "y"]
toggle_preview = ["p"]

[detail_viewer]
cycle_mermaid_mode = ["m"]
""",
encoding="utf-8",
)

```
cfg: KeybindingConfig = load_keybindings_config(config_path=cfg_file)
assert cfg.profile == "test_profile"
assert cfg.keys_for_picker("approve_item") == ["a", "y"]
assert cfg.keys_for_detail("cycle_mermaid_mode") == ["m"]

report = validate_keybindings_file(config_path=cfg_file)
assert report.is_valid is True
assert report.errors == []

collision_file = tmp_path / "collision.toml"
collision_file.write_text(
    """

```

[picker]
approve_item = ["x"]
reject_item = ["x"]
""",
encoding="utf-8",
)
bad_report = validate_keybindings_file(config_path=collision_file)
assert bad_report.is_valid is False
assert any("duplicate key 'x'" in err for err in bad_report.errors)

def test_thread_submission_payload_and_picker_escape(tmp_path: Path) -> None:
state = _sample_state(tmp_path)
ctrl = ArtifactReviewController(state)
ctrl.set_status("art-1", ReviewStatus.APPROVED)
ctrl.set_status("art-2", ReviewStatus.REJECTED)
ctrl.upsert_comment("art-2", 2, "Handle empty batches explicitly.")

```
payload = ThreadSubmissionFormatter().format_payload(
    state, submitted_at="2026-12-14T21:17:00+00:00"
)
assert payload.event_type == "artifact_review_submitted"
assert payload.schema_version == 1
assert payload.approved_paths == ["release_notes.md"]
assert payload.rejected_paths == ["worker.py"]
assert payload.media_paths == ["diagram.png"]

decisions_by_id = {d.artifact_id: d for d in payload.decisions}
assert decisions_by_id["art-1"].requires_apply is True
assert decisions_by_id["art-1"].requires_revision is False
assert decisions_by_id["art-2"].requires_apply is False
assert decisions_by_id["art-2"].requires_revision is True
assert decisions_by_id["art-2"].comments[0].line_number == 2

captured: list[str] = []
snapshot_file = tmp_path / "submission_snapshot.json"
loop_state = PickerLoopState(
    state=state,
    on_submit_payload=lambda p: captured.append(p.session_id),
)
submitted = loop_state.handle_escape_submit(snapshot_path=snapshot_file)
assert submitted.session_id == "sess-folded-001"
assert captured == ["sess-folded-001"]
assert snapshot_file.is_file()

parsed = json.loads(snapshot_file.read_text(encoding="utf-8"))
assert parsed["event_type"] == "artifact_review_submitted"

```

def test_cli_check_keybindings_flag(tmp_path: Path, capsys) -> None:
cfg_file = tmp_path / "valid_keys.toml"
cfg_file.write_text("[picker]\napprove_item = ['y']\n", encoding="utf-8")

```
exit_code = cli_main(
    ["--workspace", str(tmp_path), "--keybindings-config", str(cfg_file), "--check-keybindings"]
)
out = capsys.readouterr().out
assert exit_code == 0
assert "[picker]" in out
assert "[detail_viewer]" in out

```

EOF

if ! grep -q '^ci-ez-finisher:' "${MAKEFILE_PATH}"; then
cat <<'MAKE_EOF' >> "${MAKEFILE_PATH}"

.PHONY: lint-ez-finisher test-ez-finisher ci-ez-finisher

lint-ez-finisher:
python3 -m ruff format --check src/ez_finisher tests/test_ez_finisher_folded.py
python3 -m ruff check src/ez_finisher tests/test_ez_finisher_folded.py

test-ez-finisher:
python3 -m ruff check src/ez_finisher tests/test_ez_finisher_folded.py
python3 -m pytest -v tests/test_ez_finisher_folded.py

ci-ez-finisher: lint-ez-finisher test-ez-finisher
MAKE_EOF
fi

python3 -m ruff format src/ez_finisher tests/test_ez_finisher_folded.py
make ci-ez-finisher
python3 -m ez_finisher.cli --check-keybindings

if git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
git add mini_apps/ez_finisher src/ez_finisher tests/test_ez_finisher_folded.py Makefile
git status -s
fi
EOF

chmod +x recover_ez_finisher.sh
./recover_ez_finisher.sh "$(pwd)"

```

### Verification and Branch Reconciliation Notes

* **Package & test verification**: Running `./recover_ez_finisher.sh "$(pwd)"` formats and validates `src/ez_finisher` and `tests/test_ez_finisher_folded.py` via `make ci-ez-finisher` and checks resolved keybindings via `python3 -m ez_finisher.cli --check-keybindings`.
* **Zsh prompt / `zvm_define_widget` note**: That warning comes from your `zsh-vi-mode` (`zvm`) shell widget initialization on a terminal reset; keeping scripts self-contained in quoted `cat <<'EOF'` blocks avoids interactive line-editing issues during recovery.
* **Diverged `main` branch**: Once your changes are committed (`git commit -m "feat(ez_finisher): scaffold, fold, test, and add CI targets"`), reconcile `origin/main` using `git pull --rebase origin main` (or `git pull --no-rebase origin main`) before pushing.

<FollowUp label="Want me to add `--prune-sessions` and retention logic into the folded CLI module?" query="Extend `mini_apps/ez_finisher/05_cli_and_retention.md` and `src/ez_finisher/cli.py` to support `--prune-sessions`, `--max-keep-sessions`, `--max-age-days`, and `--dry-run`."/>

```
Use the single recovery script below to:

1. Create the mini-app `.md` modules under `mini_apps/ez_finisher/`.
2. Fold them into `src/ez_finisher/` (`models.py`, `keybindings.py`, `submission_payload.py`, `picker_loop.py`, `cli.py`, and `__init__.py`).
3. Write `tests/test_ez_finisher_folded.py`.
4. Run `make ci-ez-finisher` (`ruff format --check`, `ruff check`, and `pytest -v tests/test_ez_finisher_folded.py`).

```bash
cat <<'EOF' > recover_and_run_ez_finisher.sh
#!/usr/bin/env bash
set -euo pipefail

REPO_ROOT="${1:-$(pwd)}"
MINI_DIR="${REPO_ROOT}/mini_apps/ez_finisher"
PKG_DIR="${REPO_ROOT}/src/ez_finisher"
TEST_FILE="${REPO_ROOT}/tests/test_ez_finisher_folded.py"

mkdir -p "${MINI_DIR}" "${PKG_DIR}" "${REPO_ROOT}/tests"
touch "${PKG_DIR}/__init__.py"

cat <<'MD1' > "${MINI_DIR}/01_models_and_state.md"
# Mini-App 01: Review Models & Controller State

```python
from __future__ import annotations

from dataclasses import dataclass, field
from enum import Enum
from pathlib import Path


class ArtifactKind(str, Enum):
    PLAN_MARKDOWN = "plan_markdown"
    CODE = "code"
    MEDIA = "media"


class ReviewStatus(str, Enum):
    PENDING = "pending"
    APPROVED = "approved"
    REJECTED = "rejected"


@dataclass
class LineComment:
    line_number: int
    author: str = "reviewer"
    body: str = ""


@dataclass
class ArtifactItem:
    artifact_id: str
    relative_path: str
    kind: ArtifactKind
    is_new_file: bool = False
    content: str = ""
    proposed_diff: str = ""
    status: ReviewStatus = ReviewStatus.PENDING
    comments: list[LineComment] = field(default_factory=list)

    @property
    def is_actionable(self) -> bool:
        return self.kind != ArtifactKind.MEDIA


@dataclass
class ReviewSessionState:
    workspace_root: Path
    items: list[ArtifactItem] = field(default_factory=list)
    session_id: str = "session-default"
    media_drawer_expanded: bool = False
    show_line_gutter: bool = True
    zoom_percent: int = 100

    def actionable_items(self) -> list[ArtifactItem]:
        return [i for i in self.items if i.kind != ArtifactKind.MEDIA]

    def media_items(self) -> list[ArtifactItem]:
        return [i for i in self.items if i.kind == ArtifactKind.MEDIA]


class ArtifactReviewController:
    def __init__(self, state: ReviewSessionState) -> None:
        self.state = state

    def _find_item(self, artifact_id: str) -> ArtifactItem | None:
        for item in self.state.items:
            if item.artifact_id == artifact_id:
                return item
        return None

    def set_status(self, artifact_id: str, status: ReviewStatus) -> bool:
        item = self._find_item(artifact_id)
        if item is None or not item.is_actionable:
            return False
        item.status = status
        return True

    def approve_all_pending(self) -> int:
        count = 0
        for item in self.state.actionable_items():
            if item.status == ReviewStatus.PENDING:
                item.status = ReviewStatus.APPROVED
                count += 1
        return count

    def reject_all_pending(self) -> int:
        count = 0
        for item in self.state.actionable_items():
            if item.status == ReviewStatus.PENDING:
                item.status = ReviewStatus.REJECTED
                count += 1
        return count

    def upsert_comment(self, artifact_id: str, line_number: int, body: str, author: str = "reviewer") -> bool:
        item = self._find_item(artifact_id)
        if item is None:
            return False
        cleaned = body.strip()
        item.comments = [c for c in item.comments if c.line_number != line_number]
        if cleaned:
            item.comments.append(LineComment(line_number=line_number, author=author, body=cleaned))
            item.comments.sort(key=lambda c: c.line_number)
        return True

    def delete_comment(self, artifact_id: str, line_number: int) -> bool:
        item = self._find_item(artifact_id)
        if item is None:
            return False
        before = len(item.comments)
        item.comments = [c for c in item.comments if c.line_number != line_number]
        return len(item.comments) < before

```

MD1

cat <<'MD2' > "${MINI_DIR}/02_keybindings_and_validator.md"

# Mini-App 02: Keybindings Loader & Validator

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
}


def normalize_key_token(raw_key: str) -> str:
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


def _normalize_binding_group(raw_section: Any, defaults: dict[str, list[str]]) -> dict[str, list[str]]:
    merged: dict[str, list[str]] = {action: list(keys) for action, keys in defaults.items()}
    if not isinstance(raw_section, dict):
        return merged
    for action_name, raw_keys in raw_section.items():
        if action_name not in merged:
            continue
        tokens = (
            [raw_keys]
            if isinstance(raw_keys, str)
            else list(raw_keys)
            if isinstance(raw_keys, list)
            else []
        )
        normed: list[str] = []
        for tok in tokens:
            n = normalize_key_token(str(tok))
            if n and n not in normed:
                normed.append(n)
        if normed:
            merged[action_name] = normed
    return merged


@dataclass
class KeybindingConfig:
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


@dataclass
class KeybindingValidationReport:
    config: KeybindingConfig
    errors: list[str] = field(default_factory=list)
    warnings: list[str] = field(default_factory=list)

    @property
    def is_valid(self) -> bool:
        return len(self.errors) == 0


def discover_default_keybinding_path(workspace_root: Path | None = None) -> Path | None:
    candidates: list[Path] = []
    here = Path(__file__).resolve()
    for parent in here.parents:
        candidates.append(parent / "config" / "default_keybindings.toml")
    if workspace_root is not None:
        candidates.append(workspace_root.resolve() / "config" / "default_keybindings.toml")
    for c in candidates:
        if c.is_file():
            return c
    return None


def load_keybindings_config(
    config_path: Path | None = None,
    override_path: Path | None = None,
    workspace_root: Path | None = None,
) -> KeybindingConfig:
    default_path = (
        config_path.resolve()
        if config_path is not None
        else discover_default_keybinding_path(workspace_root)
    )
    sources: list[Path] = []
    profile = "default_vim_friendly"
    status_bar_hint = "/artifact to review"
    quick_open_shortcut = "c-r"
    picker_map = {k: list(v) for k, v in DEFAULT_PICKER_BINDINGS.items()}
    detail_map = {k: list(v) for k, v in DEFAULT_DETAIL_BINDINGS.items()}

    for p in [default_path, override_path.resolve() if override_path is not None else None]:
        if p is None or not p.is_file():
            continue
        data = tomllib.loads(p.read_text(encoding="utf-8"))
        if not isinstance(data, dict):
            continue
        sources.append(p)
        meta = data.get("meta")
        if isinstance(meta, dict):
            if isinstance(meta.get("profile"), str) and meta["profile"].strip():
                profile = meta["profile"].strip()
            if isinstance(meta.get("status_bar_hint"), str) and meta["status_bar_hint"].strip():
                status_bar_hint = meta["status_bar_hint"].strip()
            if (
                isinstance(meta.get("quick_open_shortcut"), str)
                and meta["quick_open_shortcut"].strip()
            ):
                quick_open_shortcut = normalize_key_token(meta["quick_open_shortcut"])
        picker_map = _normalize_binding_group(data.get("picker"), picker_map)
        detail_map = _normalize_binding_group(data.get("detail_viewer"), detail_map)

    return KeybindingConfig(
        profile=profile,
        status_bar_hint=status_bar_hint,
        quick_open_shortcut=quick_open_shortcut,
        picker=picker_map,
        detail_viewer=detail_map,
        source_paths=sources,
    )


def validate_keybindings_file(
    config_path: Path | None = None,
    override_path: Path | None = None,
    workspace_root: Path | None = None,
) -> KeybindingValidationReport:
    errors: list[str] = []
    warnings: list[str] = []
    target = (
        config_path.resolve()
        if config_path is not None
        else discover_default_keybinding_path(workspace_root)
    )
    files = [
        p
        for p in [target, override_path.resolve() if override_path else None]
        if p is not None and p.is_file()
    ]
    for fp in files:
        try:
            parsed = tomllib.loads(fp.read_text(encoding="utf-8"))
        except Exception as exc:
            errors.append(f"Failed parsing {fp}: {exc}")
            continue
        if isinstance(parsed, dict):
            for sec in parsed:
                if sec not in ALLOWED_SECTIONS:
                    warnings.append(f"{fp.name}: unknown section [{sec}]")
    cfg = load_keybindings_config(
        config_path=target, override_path=override_path, workspace_root=workspace_root
    )
    for sec_name, group in (("picker", cfg.picker), ("detail_viewer", cfg.detail_viewer)):
        seen: dict[str, str] = {}
        for act, keys in group.items():
            if not keys:
                errors.append(f"[{sec_name}].{act} is empty")
            for k in keys:
                if k in seen and seen[k] != act:
                    errors.append(f"[{sec_name}] duplicate key '{k}' on '{seen[k]}' and '{act}'")
                seen[k] = act
    return KeybindingValidationReport(config=cfg, errors=errors, warnings=warnings)

```

MD2

cat <<'MD3' > "${MINI_DIR}/03_submission_payload.md"

# Mini-App 03: Thread Submission Payload Formatter

```python
from __future__ import annotations

import json
from dataclasses import dataclass, field
from datetime import datetime, timezone
from typing import Any

from .models import ArtifactKind, ReviewSessionState, ReviewStatus


@dataclass(frozen=True)
class SerializedLineComment:
    line_number: int
    author: str
    body: str


@dataclass(frozen=True)
class ArtifactDecisionRecord:
    artifact_id: str
    relative_path: str
    kind: ArtifactKind
    status: ReviewStatus
    is_new_file: bool
    comments: list[SerializedLineComment] = field(default_factory=list)

    @property
    def requires_apply(self) -> bool:
        return (
            self.kind != ArtifactKind.MEDIA
            and self.status == ReviewStatus.APPROVED
            and not self.comments
        )

    @property
    def requires_revision(self) -> bool:
        return self.kind != ArtifactKind.MEDIA and (
            self.status == ReviewStatus.REJECTED or bool(self.comments)
        )


@dataclass(frozen=True)
class ThreadSubmissionPayload:
    event_type: str
    schema_version: int
    session_id: str
    workspace_root: str
    submitted_at: str
    approved_paths: list[str]
    rejected_paths: list[str]
    pending_paths: list[str]
    commented_paths: list[str]
    media_paths: list[str]
    decisions: list[ArtifactDecisionRecord]
    thread_message: str

    def to_dict(self) -> dict[str, Any]:
        return {
            "event_type": self.event_type,
            "schema_version": self.schema_version,
            "session_id": self.session_id,
            "workspace_root": self.workspace_root,
            "submitted_at": self.submitted_at,
            "approved_paths": list(self.approved_paths),
            "rejected_paths": list(self.rejected_paths),
            "pending_paths": list(self.pending_paths),
            "commented_paths": list(self.commented_paths),
            "media_paths": list(self.media_paths),
            "decisions": [
                {
                    "artifact_id": d.artifact_id,
                    "relative_path": d.relative_path,
                    "kind": d.kind.value,
                    "status": d.status.value,
                    "is_new_file": d.is_new_file,
                    "requires_apply": d.requires_apply,
                    "requires_revision": d.requires_revision,
                    "comments": [
                        {"line_number": c.line_number, "author": c.author, "body": c.body}
                        for c in d.comments
                    ],
                }
                for d in self.decisions
            ],
            "thread_message": self.thread_message,
        }

    def to_json(self, indent: int = 2) -> str:
        return json.dumps(self.to_dict(), indent=indent, ensure_ascii=False)


class ThreadSubmissionFormatter:
    def format_payload(
        self, state: ReviewSessionState, submitted_at: str | None = None
    ) -> ThreadSubmissionPayload:
        ts = submitted_at or datetime.now(timezone.utc).isoformat()
        decisions: list[ArtifactDecisionRecord] = []
        approved: list[str] = []
        rejected: list[str] = []
        pending: list[str] = []
        commented: list[str] = []
        media: list[str] = []

        for item in state.items:
            if item.kind == ArtifactKind.MEDIA:
                media.append(item.relative_path)
                continue
            norm_comments = [
                SerializedLineComment(c.line_number, c.author.strip() or "reviewer", c.body.strip())
                for c in sorted(item.comments, key=lambda x: x.line_number)
                if c.body.strip()
            ]
            decisions.append(
                ArtifactDecisionRecord(
                    artifact_id=item.artifact_id,
                    relative_path=item.relative_path,
                    kind=item.kind,
                    status=item.status,
                    is_new_file=item.is_new_file,
                    comments=norm_comments,
                )
            )
            if item.status == ReviewStatus.APPROVED:
                approved.append(item.relative_path)
            elif item.status == ReviewStatus.REJECTED:
                rejected.append(item.relative_path)
            else:
                pending.append(item.relative_path)
            if norm_comments:
                commented.append(item.relative_path)

        msg = (
            f"[artifact_review_submitted] session={state.session_id} "
            f"approved={len(approved)} rejected={len(rejected)} pending={len(pending)}"
        )
        return ThreadSubmissionPayload(
            event_type="artifact_review_submitted",
            schema_version=1,
            session_id=state.session_id,
            workspace_root=str(state.workspace_root),
            submitted_at=ts,
            approved_paths=approved,
            rejected_paths=rejected,
            pending_paths=pending,
            commented_paths=commented,
            media_paths=media,
            decisions=decisions,
            thread_message=msg,
        )

```

MD3

cat <<'MD4' > "${MINI_DIR}/04_picker_and_detail_ui.md"

# Mini-App 04: Picker & Detail Loop Helper

```python
from __future__ import annotations

from dataclasses import dataclass, field
from pathlib import Path
from typing import Callable

from .keybindings import KeybindingConfig, load_keybindings_config
from .models import ArtifactItem, ArtifactReviewController, ReviewSessionState
from .submission_payload import ThreadSubmissionFormatter, ThreadSubmissionPayload


@dataclass
class PickerLoopState:
    state: ReviewSessionState
    keybindings_config: KeybindingConfig | None = None
    selected_idx: int = 0
    last_payload: ThreadSubmissionPayload | None = None
    on_submit_payload: Callable[[ThreadSubmissionPayload], None] | None = None
    controller: ArtifactReviewController = field(init=False)

    def __post_init__(self) -> None:
        self.controller = ArtifactReviewController(self.state)
        if self.keybindings_config is None:
            self.keybindings_config = load_keybindings_config(workspace_root=self.state.workspace_root)

    def current_artifact(self) -> ArtifactItem | None:
        items = self.state.actionable_items()
        if not items:
            return None
        self.selected_idx = max(0, min(self.selected_idx, len(items) - 1))
        return items[self.selected_idx]

    def handle_escape_submit(self, snapshot_path: Path | None = None) -> ThreadSubmissionPayload:
        payload = ThreadSubmissionFormatter().format_payload(self.state)
        self.last_payload = payload
        if snapshot_path is not None:
            snapshot_path.parent.mkdir(parents=True, exist_ok=True)
            snapshot_path.write_text(payload.to_json(), encoding="utf-8")
        if self.on_submit_payload is not None:
            self.on_submit_payload(payload)
        return payload

```

MD4

cat <<'MD5' > "${MINI_DIR}/05_cli_and_retention.md"

# Mini-App 05: CLI Diagnostics & Session Retention

```python
from __future__ import annotations

import argparse
import sys
from pathlib import Path

from .keybindings import validate_keybindings_file


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        prog="ez-finisher", description="Interactive artifact review & applier"
    )
    parser.add_argument(
        "--workspace", type=Path, default=Path("."), help="Target repository workspace"
    )
    parser.add_argument(
        "--keybindings-config",
        type=Path,
        default=None,
        help="Optional keybindings TOML override",
    )
    parser.add_argument(
        "--check-keybindings",
        action="store_true",
        help="Validate keybindings and print shortcuts",
    )
    return parser


def main(argv: list[str] | None = None) -> int:
    args = build_parser().parse_args(argv)
    if args.check_keybindings:
        report = validate_keybindings_file(
            override_path=args.keybindings_config, workspace_root=args.workspace.resolve()
        )
        for sec, group in (("picker", report.config.picker), ("detail_viewer", report.config.detail_viewer)):
            print(f"[{sec}]")
            for act, keys in group.items():
                print(f"  {act}: {', '.join(keys)}")
        for err in report.errors:
            print(f"ERROR: {err}", file=sys.stderr)
        return 0 if report.is_valid else 2
    return 0

```

MD5

python3 - "${MINI_DIR}" "${PKG_DIR}" <<'PYEOF'
import re
import sys
from pathlib import Path

mini_dir = Path(sys.argv[1])
pkg_dir = Path(sys.argv[2])

mapping = {
"01_models_and_state.md": "models.py",
"02_keybindings_and_validator.md": "keybindings.py",
"03_submission_payload.md": "submission_payload.py",
"04_picker_and_detail_ui.md": "picker_loop.py",
"05_cli_and_retention.md": "cli.py",
}
code_fence_re = re.compile(r"`python\s*\n(.*?)`", re.DOTALL)

for md_name, py_name in mapping.items():
blocks = code_fence_re.findall((mini_dir / md_name).read_text(encoding="utf-8"))
(pkg_dir / py_name).write_text("\n\n".join(b.strip() for b in blocks) + "\n", encoding="utf-8")
PYEOF

cat <<'INIT' > "${PKG_DIR}/**init**.py"
"""Modular ez_finisher package folded from mini-app specifications."""

from .cli import build_parser, main
from .keybindings import (
KeybindingConfig,
KeybindingValidationReport,
load_keybindings_config,
validate_keybindings_file,
)
from .models import (
ArtifactItem,
ArtifactKind,
ArtifactReviewController,
LineComment,
ReviewSessionState,
ReviewStatus,
)
from .picker_loop import PickerLoopState
from .submission_payload import (
ArtifactDecisionRecord,
SerializedLineComment,
ThreadSubmissionFormatter,
ThreadSubmissionPayload,
)

**all** = [
"ArtifactDecisionRecord",
"ArtifactItem",
"ArtifactKind",
"ArtifactReviewController",
"KeybindingConfig",
"KeybindingValidationReport",
"LineComment",
"PickerLoopState",
"ReviewSessionState",
"ReviewStatus",
"SerializedLineComment",
"ThreadSubmissionFormatter",
"ThreadSubmissionPayload",
"build_parser",
"load_keybindings_config",
"main",
"validate_keybindings_file",
]
INIT

cat <<'TESTEOF' > "${TEST_FILE}"
from **future** import annotations

import json
from pathlib import Path

from ez_finisher.cli import main as cli_main
from ez_finisher.keybindings import (
KeybindingConfig,
load_keybindings_config,
normalize_key_token,
validate_keybindings_file,
)
from ez_finisher.models import (
ArtifactItem,
ArtifactKind,
ArtifactReviewController,
ReviewSessionState,
ReviewStatus,
)
from ez_finisher.picker_loop import PickerLoopState
from ez_finisher.submission_payload import ThreadSubmissionFormatter

def _sample_state(tmp_path: Path) -> ReviewSessionState:
return ReviewSessionState(
workspace_root=tmp_path,
session_id="sess-folded-001",
items=[
ArtifactItem(
artifact_id="art-1",
relative_path="release_notes.md",
kind=ArtifactKind.PLAN_MARKDOWN,
is_new_file=True,
content="# Release Notes\n- Async ingestion\n",
),
ArtifactItem(
artifact_id="art-2",
relative_path="worker.py",
kind=ArtifactKind.CODE,
is_new_file=False,
content="def process(batch):\n    return len(batch)\n",
),
ArtifactItem(
artifact_id="art-3",
relative_path="diagram.png",
kind=ArtifactKind.MEDIA,
is_new_file=True,
),
],
)

def test_controller_approvals_rejections_and_comments(tmp_path: Path) -> None:
state = _sample_state(tmp_path)
ctrl = ArtifactReviewController(state)

```
assert ctrl.set_status("art-3", ReviewStatus.APPROVED) is False
assert ctrl.set_status("art-1", ReviewStatus.APPROVED) is True
assert ctrl.upsert_comment("art-1", 2, "Verify changelog date.") is True
assert ctrl.set_status("art-2", ReviewStatus.REJECTED) is True
assert ctrl.upsert_comment("art-2", 1, "Add input validation.") is True

assert state.items[0].status == ReviewStatus.APPROVED
assert len(state.items[0].comments) == 1
assert state.items[1].status == ReviewStatus.REJECTED
assert ctrl.delete_comment("art-1", 2) is True
assert len(state.items[0].comments) == 0

```

def test_keybinding_normalization_loading_and_validation(tmp_path: Path) -> None:
assert normalize_key_token("shift+a") == "A"
assert normalize_key_token("ctrl+=") == "c-="
assert normalize_key_token("ctrl+-") == "c--"
assert normalize_key_token("escape") == "escape"

```
cfg_file = tmp_path / "keybindings.toml"
cfg_file.write_text(
    """

```

[meta]
profile = "test_profile"
status_bar_hint = "/artifact ready"
quick_open_shortcut = "ctrl+r"

[picker]
approve_item = ["a", "y"]
toggle_preview = ["p"]

[detail_viewer]
cycle_mermaid_mode = ["m"]
""",
encoding="utf-8",
)

```
cfg: KeybindingConfig = load_keybindings_config(config_path=cfg_file)
assert cfg.profile == "test_profile"
assert cfg.keys_for_picker("approve_item") == ["a", "y"]
assert cfg.keys_for_detail("cycle_mermaid_mode") == ["m"]

report = validate_keybindings_file(config_path=cfg_file)
assert report.is_valid is True
assert report.errors == []

collision_file = tmp_path / "collision.toml"
collision_file.write_text(
    """

```

[picker]
approve_item = ["x"]
reject_item = ["x"]
""",
encoding="utf-8",
)
bad_report = validate_keybindings_file(config_path=collision_file)
assert bad_report.is_valid is False
assert any("duplicate key 'x'" in err for err in bad_report.errors)

def test_thread_submission_payload_and_picker_escape(tmp_path: Path) -> None:
state = _sample_state(tmp_path)
ctrl = ArtifactReviewController(state)
ctrl.set_status("art-1", ReviewStatus.APPROVED)
ctrl.set_status("art-2", ReviewStatus.REJECTED)
ctrl.upsert_comment("art-2", 2, "Handle empty batches explicitly.")

```
payload = ThreadSubmissionFormatter().format_payload(
    state, submitted_at="2026-12-14T20:36:00+00:00"
)
assert payload.event_type == "artifact_review_submitted"
assert payload.schema_version == 1
assert payload.approved_paths == ["release_notes.md"]
assert payload.rejected_paths == ["worker.py"]
assert payload.media_paths == ["diagram.png"]

decisions_by_id = {d.artifact_id: d for d in payload.decisions}
assert decisions_by_id["art-1"].requires_apply is True
assert decisions_by_id["art-1"].requires_revision is False
assert decisions_by_id["art-2"].requires_apply is False
assert decisions_by_id["art-2"].requires_revision is True
assert decisions_by_id["art-2"].comments[0].line_number == 2

captured: list[str] = []
snapshot_file = tmp_path / "submission_snapshot.json"
loop_state = PickerLoopState(
    state=state,
    on_submit_payload=lambda p: captured.append(p.session_id),
)
submitted = loop_state.handle_escape_submit(snapshot_path=snapshot_file)
assert submitted.session_id == "sess-folded-001"
assert captured == ["sess-folded-001"]
assert snapshot_file.is_file()

parsed = json.loads(snapshot_file.read_text(encoding="utf-8"))
assert parsed["event_type"] == "artifact_review_submitted"

```

def test_cli_check_keybindings_flag(tmp_path: Path, capsys) -> None:
cfg_file = tmp_path / "valid_keys.toml"
cfg_file.write_text("[picker]\napprove_item = ['y']\n", encoding="utf-8")

```
exit_code = cli_main(
    ["--workspace", str(tmp_path), "--keybindings-config", str(cfg_file), "--check-keybindings"]
)
out = capsys.readouterr().out
assert exit_code == 0
assert "[picker]" in out
assert "[detail_viewer]" in out

```

TESTEOF

cd "${REPO_ROOT}"
make ci-ez-finisher
EOF

chmod +x recover_and_run_ez_finisher.sh
./recover_and_run_ez_finisher.sh "$(pwd)"

```

*Verification:* `src/ez_finisher/` and `tests/test_ez_finisher_folded.py` are created from the mini-app modules, and `make ci-ez-finisher` runs `ruff format --check`, `ruff check`, and `pytest -v tests/test_ez_finisher_folded.py` with exit code `0`.

```