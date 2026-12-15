### Repository Layout

```text
ez_finisher/
├── .github/
│   └── workflows/
│       └── ci.yml
├── .gitignore
├── pyproject.toml
├── README.md
├── config/
│   └── ez_finisher.example.toml
├── src/
│   └── ez_finisher/
│       ├── __init__.py
│       ├── cli.py
│       ├── config.py
│       └── pipeline.py
└── tests/
    ├── __init__.py
    └── test_pipeline.py

```

---

### Core Files & Scripts

#### `pyproject.toml`

```toml
[build-system]
requires = ["setuptools>=68.0"]
build-backend = "setuptools.build_meta"

[project]
name = "ez-finisher"
version = "0.1.0"
description = "Configurable task completion and post-processing pipeline for ez_finisher workflows."
readme = "README.md"
requires-python = ">=3.10"
dependencies = []

[project.optional-dependencies]
dev = [
    "pytest>=8.0",
]

[project.scripts]
ez-finisher = "ez_finisher.cli:main"

[tool.setuptools.packages.find]
where = ["src"]

```

#### `config/ez_finisher.example.toml`

```toml
[general]
project_name = "placeholder-workspace"
environment = "staging"
dry_run = true

[execution]
max_retries = 3
timeout_seconds = 30
parallel_workers = 4

[paths]
input_dir = "./artifacts/incoming"
output_dir = "./artifacts/completed"
report_path = "./artifacts/summary_report.json"

```

#### `src/ez_finisher/__init__.py`

```python
"""ez_finisher package initialization."""

__version__ = "0.1.0"

```

#### `src/ez_finisher/config.py`

```python
"""Configuration loader with descriptive placeholder defaults."""

from __future__ import annotations

from dataclasses import dataclass
from pathlib import Path
import tomllib


@dataclass
class FinisherConfig:
    project_name: str = "placeholder-workspace"
    environment: str = "staging"
    dry_run: bool = True
    max_retries: int = 3
    timeout_seconds: int = 30
    parallel_workers: int = 4
    input_dir: Path = Path("./artifacts/incoming")
    output_dir: Path = Path("./artifacts/completed")
    report_path: Path = Path("./artifacts/summary_report.json")


def load_config(config_path: Path | None = None) -> FinisherConfig:
    """Load TOML configuration if provided, falling back to safe defaults."""
    cfg = FinisherConfig()
    if config_path is None:
        return cfg

    if not config_path.exists():
        raise FileNotFoundError(f"Configuration file not found: {config_path}")

    with config_path.open("rb") as handle:
        data = tomllib.load(handle)

    general = data.get("general", {})
    execution = data.get("execution", {})
    paths = data.get("paths", {})

    cfg.project_name = str(general.get("project_name", cfg.project_name))
    cfg.environment = str(general.get("environment", cfg.environment))
    cfg.dry_run = bool(general.get("dry_run", cfg.dry_run))

    cfg.max_retries = int(execution.get("max_retries", cfg.max_retries))
    cfg.timeout_seconds = int(execution.get("timeout_seconds", cfg.timeout_seconds))
    cfg.parallel_workers = int(execution.get("parallel_workers", cfg.parallel_workers))

    cfg.input_dir = Path(paths.get("input_dir", cfg.input_dir))
    cfg.output_dir = Path(paths.get("output_dir", cfg.output_dir))
    cfg.report_path = Path(paths.get("report_path", cfg.report_path))
    return cfg

```

#### `src/ez_finisher/pipeline.py`

```python
"""Core finisher pipeline logic."""

from __future__ import annotations

from dataclasses import dataclass, asdict
from datetime import datetime, timezone
import json
from pathlib import Path

from ez_finisher.config import FinisherConfig


@dataclass
class PipelineResult:
    project_name: str
    environment: str
    dry_run: bool
    processed_count: int
    processed_files: list[str]
    generated_at: str


def run_finisher(config: FinisherConfig) -> PipelineResult:
    """Scan incoming artifacts and produce a deterministic completion summary."""
    config.input_dir.mkdir(parents=True, exist_ok=True)
    if not config.dry_run:
        config.output_dir.mkdir(parents=True, exist_ok=True)
        config.report_path.parent.mkdir(parents=True, exist_ok=True)

    candidates = sorted(
        p.name for p in config.input_dir.iterdir() if p.is_file()
    )

    if not config.dry_run:
        for name in candidates:
            src_file = config.input_dir / name
            dst_file = config.output_dir / name
            dst_file.write_bytes(src_file.read_bytes())

    result = PipelineResult(
        project_name=config.project_name,
        environment=config.environment,
        dry_run=config.dry_run,
        processed_count=len(candidates),
        processed_files=candidates,
        generated_at=datetime.now(timezone.utc).isoformat(),
    )

    if not config.dry_run:
        config.report_path.write_text(
            json.dumps(asdict(result), indent=2),
            encoding="utf-8",
        )

    return result

```

#### `src/ez_finisher/cli.py`

```python
"""Command-line entry point for ez_finisher."""

from __future__ import annotations

import argparse
import json
from dataclasses import asdict
from pathlib import Path

from ez_finisher.config import load_config
from ez_finisher.pipeline import run_finisher


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        prog="ez-finisher",
        description="Run the ez_finisher artifact completion pipeline.",
    )
    parser.add_argument(
        "--config",
        type=Path,
        default=None,
        help="Path to a TOML configuration file (uses built-in defaults if omitted).",
    )
    parser.add_argument(
        "--apply",
        action="store_true",
        help="Write output files and summary report (overrides dry_run=true).",
    )
    return parser


def main(argv: list[str] | None = None) -> int:
    parser = build_parser()
    args = parser.parse_args(argv)

    config = load_config(args.config)
    if args.apply:
        config.dry_run = False

    result = run_finisher(config)
    print(json.dumps(asdict(result), indent=2))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())

```

#### `tests/test_pipeline.py`

```python
"""Tests for ez_finisher configuration and pipeline execution."""

from pathlib import Path

from ez_finisher.config import FinisherConfig, load_config
from ez_finisher.pipeline import run_finisher


def test_default_config_is_dry_run() -> None:
    cfg = load_config(None)
    assert cfg.dry_run is True
    assert cfg.project_name == "placeholder-workspace"


def test_pipeline_apply_writes_outputs_and_report(tmp_path: Path) -> None:
    incoming = tmp_path / "incoming"
    outgoing = tmp_path / "outgoing"
    report = tmp_path / "report.json"
    incoming.mkdir()
    (incoming / "sample.txt").write_text("hello finisher", encoding="utf-8")

    cfg = FinisherConfig(
        project_name="test-project",
        environment="ci",
        dry_run=False,
        input_dir=incoming,
        output_dir=outgoing,
        report_path=report,
    )

    result = run_finisher(cfg)
    assert result.processed_count == 1
    assert result.processed_files == ["sample.txt"]
    assert (outgoing / "sample.txt").read_text(encoding="utf-8") == "hello finisher"
    assert report.exists()

```

#### `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install package and dev dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -e ".[dev]"
      - name: Run unit tests
        run: pytest -v

```

#### `.gitignore` & `README.md`

```gitignore
__pycache__/
*.py[cod]
*.egg-info/
build/
dist/
.pytest_cache/
artifacts/

```

```markdown
# ez_finisher

Starter repository for `ez_finisher` with safe dry-run defaults, TOML configuration, and a unit-tested pipeline.

## Quickstart

```bash
pip install -e ".[dev]"
pytest
ez-finisher --config config/ez_finisher.example.toml
ez-finisher --config config/ez_finisher.example.toml --apply

```

```

<ElicitationsGroup message="How would you like to build out this repository next?">
  <Elicitation label="Add async batch workers and retry backoff" query="Update src/ez_finisher/pipeline.py to add concurrent worker execution with exponential retry backoff and unit tests."/>
  <Elicitation label="Adapt to TypeScript/Node instead of Python" query="Convert the ez_finisher repository scaffold into a TypeScript Node.js project with package.json, tsconfig, CLI script, and tests."/>
</ElicitationsGroup>

```