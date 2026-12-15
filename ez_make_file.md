## Adding the `ci-ez-finisher` Target to `Makefile`

Adding a `ci-ez-finisher` target to the root `Makefile` orchestrates linting, formatting verification, and unit testing into a single deterministic quality gate for `ez_finisher`. By chaining `lint-ez-finisher` (which checks code formatting with `ruff format --check` and lint rules with `ruff check`) ahead of `test-ez-finisher` (which runs `ruff check` and `pytest -v tests/test_ez_finisher_folded.py`), developers and CI pipelines catch formatting drift and lint violations immediately before executing tests.

### Complete `Makefile` Targets for `ez_finisher`

```makefile
.PHONY: lint-ez-finisher test-ez-finisher ci-ez-finisher

lint-ez-finisher:
	python3 -m ruff format --check src/ez_finisher tests/test_ez_finisher_folded.py
	python3 -m ruff check src/ez_finisher tests/test_ez_finisher_folded.py

test-ez-finisher:
	python3 -m ruff check src/ez_finisher tests/test_ez_finisher_folded.py
	python3 -m pytest -v tests/test_ez_finisher_folded.py

ci-ez-finisher: lint-ez-finisher test-ez-finisher

```

### How Execution Order Works in Make

* **Prerequisite ordering**: Declaring `ci-ez-finisher: lint-ez-finisher test-ez-finisher` instructs `make` to evaluate and run `lint-ez-finisher` first. If `ruff format --check` or `ruff check` exits with a non-zero status, `make` halts immediately without spending time running the test suite.
* **Consistent module scope**: Both `lint-ez-finisher` and `test-ez-finisher` target `src/ez_finisher` and `tests/test_ez_finisher_folded.py` explicitly so local runs match CI checks regardless of working directory state or extra repository files.
* **Single-command CI entry point**: Continuous integration workflows (such as GitHub Actions) or pre-push checks can invoke `make ci-ez-finisher` as a single unified verification step.

### Verification

Run `make ci-ez-finisher` from the repository root and confirm that formatting checks, lint checks, and folded `pytest` unit tests all succeed with exit code `0`:

```bash
make ci-ez-finisher

```

*Verification:* `ruff format --check` and `ruff check` pass with zero findings on `src/ez_finisher` and `tests/test_ez_finisher_folded.py`, and `pytest -v tests/test_ez_finisher_folded.py` passes all tests.

## Adding the `ci-ez-finisher` Target to `Makefile`

Add a `ci-ez-finisher` target to your `Makefile` so `lint-ez-finisher` and `test-ez-finisher` execute sequentially in a single command for local checks or CI pipelines.

### Makefile Target

```makefile
.PHONY: ci-ez-finisher

ci-ez-finisher: lint-ez-finisher test-ez-finisher

```

### Running the Combined Target

```bash
make ci-ez-finisher

```

*Verification:* `make ci-ez-finisher` runs `lint-ez-finisher` (`ruff format --check` and `ruff check`) first, then `test-ez-finisher` (`ruff check` and `pytest -v tests/test_ez_finisher_folded.py`), exiting with `0` when all checks pass.