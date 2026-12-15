## Unit Test Suite for Folded `ez_finisher` Modules (`tests/test_ez_finisher_folded.py`)

Below is a self-contained `pytest` test suite under `tests/test_ez_finisher_folded.py` that exercises the folded `ez_finisher` package modules (`models.py`, `keybindings.py`, `submission_payload.py`, `picker_loop.py`, and `cli.py`).

```python
from __future__ import annotations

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


def test_keybinding_normalization_loading_and_validation(tmp_path: Path) -> None:
    assert normalize_key_token("shift+a") == "A"
    assert normalize_key_token("ctrl+=") == "c-="
    assert normalize_key_token("ctrl+-") == "c--"
    assert normalize_key_token("escape") == "escape"

    cfg_file = tmp_path / "keybindings.toml"
    cfg_file.write_text(
        """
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

    payload = ThreadSubmissionFormatter().format_payload(state, submitted_at="2026-12-14T20:36:00+00:00")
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


def test_cli_check_keybindings_flag(tmp_path: Path, capsys) -> None:
    cfg_file = tmp_path / "valid_keys.toml"
    cfg_file.write_text("[picker]\napprove_item = ['y']\n", encoding="utf-8")

    exit_code = cli_main(["--workspace", str(tmp_path), "--keybindings-config", str(cfg_file), "--check-keybindings"])
    out = capsys.readouterr().out
    assert exit_code == 0
    assert "[picker]" in out
    assert "[detail_viewer]" in out

```

### Running the Suite

```bash
pytest -v tests/test_ez_finisher_folded.py

```