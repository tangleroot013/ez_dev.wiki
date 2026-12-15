## Modular `ez_finisher` Scaffold & Fold/Merge Script

Use the quoted heredoc script below to scaffold `ez_finisher` into self-contained `.md` Python mini-app modules under `mini_apps/ez_finisher/` and fold/merge them into the package layout (`src/ez_finisher/`) with `mkdir`, `touch`, `git`, and `python`.

### 1. Scaffold Independent Mini-App `.md` Scripts (`scaffold_ez_finisher_mini_apps.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO_ROOT="${1:-$(pwd)}"
MINI_DIR="${REPO_ROOT}/mini_apps/ez_finisher"

mkdir -p "${MINI_DIR}"
cd "${REPO_ROOT}"

touch \
  "${MINI_DIR}/01_models_and_state.md" \
  "${MINI_DIR}/02_keybindings_and_validator.md" \
  "${MINI_DIR}/03_submission_payload.md" \
  "${MINI_DIR}/04_picker_and_detail_ui.md" \
  "${MINI_DIR}/05_cli_and_retention.md"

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


def _normalize_binding_group(raw_section: Any, defaults: dict[str, list[str]]) -> dict[str, list[str]]:
    merged: dict[str, list[str]] = {action: list(keys) for action, keys in defaults.items()}
    if not isinstance(raw_section, dict):
        return merged
    for action_name, raw_keys in raw_section.items():
        if action_name not in merged:
            continue
        tokens = [raw_keys] if isinstance(raw_keys, str) else list(raw_keys) if isinstance(raw_keys, list) else []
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
    picker: dict[str, list[str]] = field(default_factory=lambda: {k: list(v) for k, v in DEFAULT_PICKER_BINDINGS.items()})
    detail_viewer: dict[str, list[str]] = field(default_factory=lambda: {k: list(v) for k, v in DEFAULT_DETAIL_BINDINGS.items()})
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
    default_path = config_path.resolve() if config_path is not None else discover_default_keybinding_path(workspace_root)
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
        source_paths=sources,
    )


def validate_keybindings_file(
    config_path: Path | None = None,
    override_path: Path | None = None,
    workspace_root: Path | None = None,
) -> KeybindingValidationReport:
    errors: list[str] = []
    warnings: list[str] = []
    target = config_path.resolve() if config_path is not None else discover_default_keybinding_path(workspace_root)
    files = [p for p in [target, override_path.resolve() if override_path else None] if p is not None and p.is_file()]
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
    cfg = load_keybindings_config(config_path=target, override_path=override_path, workspace_root=workspace_root)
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

from .models import ArtifactKind, LineComment, ReviewSessionState, ReviewStatus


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
        return self.kind != ArtifactKind.MEDIA and self.status == ReviewStatus.APPROVED and not self.comments

    @property
    def requires_revision(self) -> bool:
        return self.kind != ArtifactKind.MEDIA and (self.status == ReviewStatus.REJECTED or bool(self.comments))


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
    def format_payload(self, state: ReviewSessionState, submitted_at: str | None = None) -> ThreadSubmissionPayload:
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
from .models import ArtifactItem, ReviewSessionState
from .state import ArtifactReviewController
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
    parser = argparse.ArgumentParser(prog="ez-finisher", description="Interactive artifact review & applier")
    parser.add_argument("--workspace", type=Path, default=Path("."), help="Target repository workspace")
    parser.add_argument("--keybindings-config", type=Path, default=None, help="Optional keybindings TOML override")
    parser.add_argument("--check-keybindings", action="store_true", help="Validate keybindings and print shortcuts")
    return parser


def main(argv: list[str] | None = None) -> int:
    args = build_parser().parse_args(argv)
    if args.check_keybindings:
        report = validate_keybindings_file(override_path=args.keybindings_config, workspace_root=args.workspace.resolve())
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

echo "Scaffolded mini-app .md scripts into ${MINI_DIR}"

```

### 2. Fold & Merge `.md` Python Blocks into `src/ez_finisher/` (`fold_and_merge_ez_finisher.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO_ROOT="${1:-$(pwd)}"
MINI_DIR="${REPO_ROOT}/mini_apps/ez_finisher"
PKG_DIR="${REPO_ROOT}/src/ez_finisher"

mkdir -p "${PKG_DIR}"
touch "${PKG_DIR}/__init__.py"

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

code_fence_re = re.compile(r"```python\s*\n(.*?)```", re.DOTALL)

for md_name, py_name in MAPPING.items():
    md_path = mini_dir / md_name
    if not md_path.is_file():
        raise FileNotFoundError(f"Missing mini-app script: {md_path}")
    text = md_path.read_text(encoding="utf-8")
    blocks = code_fence_re.findall(text)
    if not blocks:
        raise ValueError(f"No ```python block found in {md_path}")
    target_py = pkg_dir / py_name
    target_py.write_text("\n\n".join(b.strip() for b in blocks) + "\n", encoding="utf-8")
    print(f"Folded {md_name} -> {target_py.relative_to(mini_dir.parent.parent)}")
PYEOF

cat <<'EOF' > "${PKG_DIR}/__init__.py"
"""Modular ez_finisher package folded from mini-app specifications."""

from .cli import build_parser, main
from .keybindings import KeybindingConfig, KeybindingValidationReport, load_keybindings_config, validate_keybindings_file
from .models import ArtifactItem, ArtifactKind, ArtifactReviewController, LineComment, ReviewSessionState, ReviewStatus
from .picker_loop import PickerLoopState
from .submission_payload import ArtifactDecisionRecord, SerializedLineComment, ThreadSubmissionFormatter, ThreadSubmissionPayload

__all__ = [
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

if git -C "${REPO_ROOT}" rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  git -C "${REPO_ROOT}" add "${MINI_DIR}" "${PKG_DIR}"
  git -C "${REPO_ROOT}" status -s
  echo "Ready to commit with: git commit -m 'feat(ez_finisher): scaffold and fold mini-app modules'"
fi

```

### 3. Run Both Scripts in Sequence

```bash
chmod +x scaffold_ez_finisher_mini_apps.sh fold_and_merge_ez_finisher.sh
./scaffold_ez_finisher_mini_apps.sh "$(pwd)"
./fold_and_merge_ez_finisher.sh "$(pwd)"
python3 -m ruff check src/ez_finisher
python3 -c "import ez_finisher; print('Loaded:', ez_finisher.__all__)"

```## Modular `ez_finisher` Scaffold & Fold/Merge Script

Use the quoted heredoc script below to scaffold `ez_finisher` into self-contained `.md` Python mini-app modules under `mini_apps/ez_finisher/` and fold/merge them into the package layout (`src/ez_finisher/`) with `mkdir`, `touch`, `git`, and `python`.

### 1. Scaffold Independent Mini-App `.md` Scripts (`scaffold_ez_finisher_mini_apps.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO_ROOT="${1:-$(pwd)}"
MINI_DIR="${REPO_ROOT}/mini_apps/ez_finisher"

mkdir -p "${MINI_DIR}"
cd "${REPO_ROOT}"

touch \
  "${MINI_DIR}/01_models_and_state.md" \
  "${MINI_DIR}/02_keybindings_and_validator.md" \
  "${MINI_DIR}/03_submission_payload.md" \
  "${MINI_DIR}/04_picker_and_detail_ui.md" \
  "${MINI_DIR}/05_cli_and_retention.md"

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


def _normalize_binding_group(raw_section: Any, defaults: dict[str, list[str]]) -> dict[str, list[str]]:
    merged: dict[str, list[str]] = {action: list(keys) for action, keys in defaults.items()}
    if not isinstance(raw_section, dict):
        return merged
    for action_name, raw_keys in raw_section.items():
        if action_name not in merged:
            continue
        tokens = [raw_keys] if isinstance(raw_keys, str) else list(raw_keys) if isinstance(raw_keys, list) else []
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
    picker: dict[str, list[str]] = field(default_factory=lambda: {k: list(v) for k, v in DEFAULT_PICKER_BINDINGS.items()})
    detail_viewer: dict[str, list[str]] = field(default_factory=lambda: {k: list(v) for k, v in DEFAULT_DETAIL_BINDINGS.items()})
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
    default_path = config_path.resolve() if config_path is not None else discover_default_keybinding_path(workspace_root)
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
        source_paths=sources,
    )


def validate_keybindings_file(
    config_path: Path | None = None,
    override_path: Path | None = None,
    workspace_root: Path | None = None,
) -> KeybindingValidationReport:
    errors: list[str] = []
    warnings: list[str] = []
    target = config_path.resolve() if config_path is not None else discover_default_keybinding_path(workspace_root)
    files = [p for p in [target, override_path.resolve() if override_path else None] if p is not None and p.is_file()]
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
    cfg = load_keybindings_config(config_path=target, override_path=override_path, workspace_root=workspace_root)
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

from .models import ArtifactKind, LineComment, ReviewSessionState, ReviewStatus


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
        return self.kind != ArtifactKind.MEDIA and self.status == ReviewStatus.APPROVED and not self.comments

    @property
    def requires_revision(self) -> bool:
        return self.kind != ArtifactKind.MEDIA and (self.status == ReviewStatus.REJECTED or bool(self.comments))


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
    def format_payload(self, state: ReviewSessionState, submitted_at: str | None = None) -> ThreadSubmissionPayload:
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
from .models import ArtifactItem, ReviewSessionState
from .state import ArtifactReviewController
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
    parser = argparse.ArgumentParser(prog="ez-finisher", description="Interactive artifact review & applier")
    parser.add_argument("--workspace", type=Path, default=Path("."), help="Target repository workspace")
    parser.add_argument("--keybindings-config", type=Path, default=None, help="Optional keybindings TOML override")
    parser.add_argument("--check-keybindings", action="store_true", help="Validate keybindings and print shortcuts")
    return parser


def main(argv: list[str] | None = None) -> int:
    args = build_parser().parse_args(argv)
    if args.check_keybindings:
        report = validate_keybindings_file(override_path=args.keybindings_config, workspace_root=args.workspace.resolve())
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

echo "Scaffolded mini-app .md scripts into ${MINI_DIR}"

```

### 2. Fold & Merge `.md` Python Blocks into `src/ez_finisher/` (`fold_and_merge_ez_finisher.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO_ROOT="${1:-$(pwd)}"
MINI_DIR="${REPO_ROOT}/mini_apps/ez_finisher"
PKG_DIR="${REPO_ROOT}/src/ez_finisher"

mkdir -p "${PKG_DIR}"
touch "${PKG_DIR}/__init__.py"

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

code_fence_re = re.compile(r"```python\s*\n(.*?)```", re.DOTALL)

for md_name, py_name in MAPPING.items():
    md_path = mini_dir / md_name
    if not md_path.is_file():
        raise FileNotFoundError(f"Missing mini-app script: {md_path}")
    text = md_path.read_text(encoding="utf-8")
    blocks = code_fence_re.findall(text)
    if not blocks:
        raise ValueError(f"No ```python block found in {md_path}")
    target_py = pkg_dir / py_name
    target_py.write_text("\n\n".join(b.strip() for b in blocks) + "\n", encoding="utf-8")
    print(f"Folded {md_name} -> {target_py.relative_to(mini_dir.parent.parent)}")
PYEOF

cat <<'EOF' > "${PKG_DIR}/__init__.py"
"""Modular ez_finisher package folded from mini-app specifications."""

from .cli import build_parser, main
from .keybindings import KeybindingConfig, KeybindingValidationReport, load_keybindings_config, validate_keybindings_file
from .models import ArtifactItem, ArtifactKind, ArtifactReviewController, LineComment, ReviewSessionState, ReviewStatus
from .picker_loop import PickerLoopState
from .submission_payload import ArtifactDecisionRecord, SerializedLineComment, ThreadSubmissionFormatter, ThreadSubmissionPayload

__all__ = [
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

if git -C "${REPO_ROOT}" rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  git -C "${REPO_ROOT}" add "${MINI_DIR}" "${PKG_DIR}"
  git -C "${REPO_ROOT}" status -s
  echo "Ready to commit with: git commit -m 'feat(ez_finisher): scaffold and fold mini-app modules'"
fi

```

### 3. Run Both Scripts in Sequence

```bash
chmod +x scaffold_ez_finisher_mini_apps.sh fold_and_merge_ez_finisher.sh
./scaffold_ez_finisher_mini_apps.sh "$(pwd)"
./fold_and_merge_ez_finisher.sh "$(pwd)"
python3 -m ruff check src/ez_finisher
python3 -c "import ez_finisher; print('Loaded:', ez_finisher.__all__)"

```