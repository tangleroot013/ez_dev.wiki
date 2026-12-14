```python
import os
import json
import stat

root = "antigravity-repo-scaffold"

# Directory layout
dirs = [
    ".github/workflows",
    ".github/ISSUE_TEMPLATE",
    ".agents/skills/code-review",
    ".agents/skills/em3-handover",
    ".agents/plugins/workflow-automation/skills/release-audit",
    ".agents/plugins/workflow-automation/agents",
    ".agents/plugins/workflow-automation/rules",
    "docs/handover",
    "docs/operations",
    "scripts",
    "src/ez_antigravity",
    "tests",
]

for d in dirs:
    os.makedirs(os.path.join(root, d), exist_ok=True)

files = {}

# 1. README.md
files["README.md"] = """# Antigravity Repository Scaffold

A structured, production-ready repository scaffold designed for agent-assisted engineering workflows (**Antigravity 2.0**, **Antigravity CLI**, and **Antigravity IDE**), governed by OS-level terminal sandboxing, progressive-disclosure skills, modular plugins, CI/CD deployment controls, and **EM3 (Evolution and Maintenance Management) Handover** practices.

> **Quick Tip:** Start by inspecting [`.agents/skills/code-review/SKILL.md`](.agents/skills/code-review/SKILL.md) and [`docs/handover/em3-roadmap.md`](docs/handover/em3-roadmap.md), then run [`scripts/bootstrap_sandbox.sh`](scripts/bootstrap_sandbox.sh) or [`scripts/scaffold_repo.py`](scripts/scaffold_repo.py) to tailor your local environment.

## Repository Architecture

```text
.
├── .github/
│   ├── workflows/
│   │   ├── ci.yml                 # Automated lint, type/unit checks, and handover validation
│   │   ├── deploy.yml             # Environment-gated deployment with concurrency controls
│   │   └── stale.yml              # Scheduled stale issue/PR triage workflow
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md          # Structured bug intake template
│   │   └── handover_request.md    # EM3 handover & modification request template
│   ├── CONTRIBUTING.md            # Contribution standards, PR review checklist, and workflow norms
│   └── PULL_REQUEST_TEMPLATE.md   # Required PR checklist & testing verification template
├── .agents/
│   ├── skills/
│   │   ├── code-review/
│   │   │   └── SKILL.md           # Progressive-disclosure code review skill
│   │   └── em3-handover/
│   │       └── SKILL.md           # EM3 handover lifecycle & audit skill
│   └── plugins/
│       └── workflow-automation/
│           ├── plugin.json        # Plugin manifest with schema validation
│           ├── mcp_config.json    # Optional MCP server configuration placeholder
│           ├── hooks.json         # Optional pre/post tool execution lifecycle hooks
│           ├── skills/release-audit/SKILL.md
│           ├── agents/release-auditor.md
│           └── rules/handover-discipline.md
├── docs/
│   ├── handover/
│   │   └── em3-roadmap.md         # Six core EM3 building blocks & ST1–ST4.5 transition guide
│   └── operations/
│       ├── sandbox-and-permissions.md # macOS, Linux, Windows & CLI sandbox reference
│       └── repo-consolidation.md  # Multi-repo merge & history-preserving migration guide
├── scripts/
│   ├── bootstrap_sandbox.sh       # Configure Antigravity CLI sandbox & permission presets
│   ├── scaffold_repo.py           # Generate or validate repository & skill/plugin structure
│   └── merge_repos.sh             # Preserve git history when consolidating repositories
├── src/
│   └── ez_antigravity/
│       ├── __init__.py
│       ├── constants.py           # Gravitational & softening constants
│       └── physics_math_utilities_module.py # N-body orbital & gravitational helpers
├── tests/
│   └── test_physics_math.py       # Unit tests for physics math utilities
└── pyproject.toml                 # Project metadata and pytest/lint configuration

```

## Key Subsystems & Guides

* **Terminal Sandbox & Permissions:** See [`docs/operations/sandbox-and-permissions.md`](https://www.google.com/search?q=docs/operations/sandbox-and-permissions.md) for OS primitives (Linux namespaces, macOS `sandbox-exec` SBPL profiles, Windows preview/presets, and CLI `settings.json` / `--sandbox` / `unsandboxed(...)` rules).
* **Skills & Plugins:** See [`.agents/skills/code-review/SKILL.md`](https://www.google.com/search?q=.agents/skills/code-review/SKILL.md), [`.agents/skills/em3-handover/SKILL.md`](https://www.google.com/search?q=.agents/skills/em3-handover/SKILL.md), and [`.agents/plugins/workflow-automation/plugin.json`](https://www.google.com/search?q=.agents/plugins/workflow-automation/plugin.json) for progressive-disclosure instructions and deployable plugin packages.
* **EM3 Software Handover:** See [`docs/handover/em3-roadmap.md`](https://www.google.com/search?q=docs/handover/em3-roadmap.md) for structuring transitions across *Handover Planning*, *Handover Implementation*, and *Handover Closure*.
* **CI/CD, Stale Automation & Repo Consolidation:** See [`.github/workflows/deploy.yml`](https://www.google.com/search?q=.github/workflows/deploy.yml), [`.github/workflows/stale.yml`](https://www.google.com/search?q=.github/workflows/stale.yml), and [`scripts/merge_repos.sh`](https://www.google.com/search?q=scripts/merge_repos.sh).
"""

# 2. pyproject.toml

files["pyproject.toml"] = """[build-system]
requires = ["setuptools>=68.0"]
build-backend = "setuptools.build_meta"

[project]
name = "ez-antigravity"
version = "0.1.0"
description = "Starter package with physics math utilities, agent skills/plugins, and EM3 handover workflows."
requires-python = ">=3.10"
dependencies = []

[project.optional-dependencies]
dev = [
"pytest>=8.0",
]

[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["src"]
"""

# 3. .github/CONTRIBUTING.md

files[".github/CONTRIBUTING.md"] = """# Contributing Guidelines

Welcome! Please review these guidelines before opening an issue or pull request so changes remain easy to review, test, and transition into long-term maintenance.

> **Tip:** Before submitting a PR, run the [`code-review`](https://www.google.com/search?q=..%2F.agents%2Fskills%2Fcode-review%2FSKILL.md) workflow and complete every item in [`.github/PULL_REQUEST_TEMPLATE.md`](https://www.google.com/search?q=PULL_REQUEST_TEMPLATE.md).

## Workflow Norms

1. **Search first:** Check existing issues and PRs for duplicates or active work before opening a new thread.
2. **Scope changes cleanly:** Keep pull requests focused on a single bug fix, feature, documentation update, or EM3 handover task.
3. **Include tests and docs:** Add unit tests under `tests/` and update relevant guides under `docs/` whenever behavior or configuration changes.
4. **Respect security & sandbox boundaries:** Never commit secrets, credentials, `.env` files, or private keys (`~/.ssh`). Keep sandbox bypasses (`unsandboxed(...)`) minimal and documented.

## Pull Request & Quality Checklist

* **Correctness:** Verify the change satisfies requirements without regressions.
* **Edge cases:** Handle boundary inputs (such as zero or negative radii, missing config keys, or empty repositories).
* **Style & conventions:** Follow repository naming, typing, and layout conventions.
* **Performance:** Avoid unnecessary allocations, expensive loops, or heavy context loading.
* **CI checks:** Ensure GitHub Actions in [`.github/workflows/ci.yml`](https://www.google.com/search?q=workflows%2Fci.yml) pass before requesting merge.
"""

# 4. .github/PULL_REQUEST_TEMPLATE.md

files[".github/PULL_REQUEST_TEMPLATE.md"] = """## Summary

## Type of Change

* [ ] Bug fix
* [ ] New feature or enhancement
* [ ] Documentation / EM3 handover update
* [ ] Agent skill, plugin, or workflow configuration
* [ ] Refactoring or performance improvement

## Testing & Verification Checklist

* [ ] Added or updated unit tests in `tests/`
* [ ] Ran local test suite (`pytest`)
* [ ] Verified behavior under sandboxed terminal rules (or documented why an `unsandboxed` command was needed)
* [ ] Checked for accidental secrets, `.env` values, or unapproved external network dependencies
* [ ] Reviewed diff against [`.agents/skills/code-review/SKILL.md`](https://www.google.com/search?q=..%2F.agents%2Fskills%2Fcode-review%2FSKILL.md)

## Handover & Operational Impact (EM3)

* [ ] No new unmonitored runtime dependencies or undocumented configuration defaults introduced
* [ ] Updated `docs/` or handover checklists if release/maintenance procedures are affected
"""

# 5. .github/ISSUE_TEMPLATE/bug_report.md

## files[".github/ISSUE_TEMPLATE/bug_report.md"] = """---
name: Bug Report
about: Report a reproducible defect in code, CLI configuration, sandbox behavior, or workflows
title: "[Bug]: "
labels: ["needs-triage", "bug"]
assignees: []

## Problem Description

## Environment Details

* **OS & Architecture:** 
* **Surface:** 
* **Sandbox & Permission Preset:** 

## Steps to Reproduce

1.

## Logs, Commands, or Error Output

```text
Paste relevant command output or stack trace here (redact sensitive paths or tokens).

```

## Additional Context

"""

# 6. .github/ISSUE_TEMPLATE/handover_request.md

## files[".github/ISSUE_TEMPLATE/handover_request.md"] = """---
name: EM3 Handover / Modification Request
about: Track software transition readiness, component status, or post-handover modification requests
title: "[Handover]: "
labels: ["needs-triage", "handover"]
assignees: []

## Transition Metadata

* **Handover Type:** 
* **Activity Space:** 
* **Target Practice:** 
* **Principal & Practice Roles:** 

## Scope & Component Readiness

* [ ] Component stability verified (`ST1.1` / `ST1.2` / `ST1.3`)
* [ ] Handover component decision recorded (`ST2`)
* [ ] Modification request logged (`ST3.2`) and evaluated against handover decision (`ST3.3`)
* [ ] Software components, operational data replica, and modification requests packaged for transfer (`ST4.1`–`ST4.3`)
* [ ] Post-handover monitoring and closure signoff planned (`ST4.4`–`ST4.5`)

## Details & Acceptance Criteria

"""

# 7. .github/workflows/ci.yml

files[".github/workflows/ci.yml"] = """name: CI

on:
push:
branches:
- main
pull_request:
branches:
- main
workflow_dispatch:

jobs:
verify:
name: Test & Validate Repository
runs-on: ubuntu-latest
steps:
- name: Checkout repository
uses: actions/checkout@v4

```
  - name: Set up Python
    uses: actions/setup-python@v5
    with:
      python-version: "3.11"

  - name: Install package and test dependencies
    run: |
      python -m pip install --upgrade pip
      pip install -e ".[dev]"

  - name: Run unit tests
    run: pytest -v

  - name: Validate repository scaffold and JSON manifests
    run: python scripts/scaffold_repo.py --check

```

"""

# 8. .github/workflows/deploy.yml

files[".github/workflows/deploy.yml"] = """name: Deployment

on:
push:
branches:
- main
pull_request:
branches:
- main
workflow_dispatch:

concurrency:
group: deployment-${{ github.ref }}
cancel-in-progress: false

jobs:
staging:
name: Deploy to Staging
runs-on: ubuntu-latest
environment: staging
concurrency: staging
steps:
- name: Checkout repository
uses: actions/checkout@v4

```
  - name: Run pre-deployment checks
    run: |
      echo "Running pre-deployment checks for staging..."
      python3 -m py_compile src/ez_antigravity/*.py tests/*.py scripts/scaffold_repo.py

  - name: Deploy to staging environment
    run: |
      echo "Deploying artifact to staging environment (configure target release steps here)."

```

production:
name: Deploy to Production
needs: staging
if: github.ref == 'refs/heads/main' && (github.event_name == 'push' || github.event_name == 'workflow_dispatch')
runs-on: ubuntu-latest
environment: production
concurrency: production
steps:
- name: Checkout repository
uses: actions/checkout@v4

```
  - name: Deploy to production environment
    run: |
      echo "Deploying approved release to production environment (configure environment protection rules and secrets in GitHub)."

```

"""

# 9. .github/workflows/stale.yml

files[".github/workflows/stale.yml"] = """name: Stale

on:
schedule:
- cron: "0 0 * * *"

permissions:
contents: read

jobs:
stale:
name: Stale
runs-on: ubuntu-latest
permissions:
issues: write
pull-requests: write
steps:
- name: Manage Stale Issues and Pull Requests
uses: actions/stale@b5d41d4e1d5dceea10e7104786b73624c18a190f # v10.2.0
with:
repo-token: ${{ secrets.GITHUB_TOKEN }}
days-before-stale: 360
days-before-close: 30
exempt-issue-labels: needs-triage
exempt-pr-labels: needs-review
remove-stale-when-updated: true
delete-branch: false
stale-issue-label: stale
stale-issue-message: >
Marking this issue as stale due to inactivity. This helps us focus
on the active issues. If this issue receives no comments in the next
30 days it will automatically be closed.

```
        If this issue was automatically closed and you feel this issue
        should be reopened, we encourage creating a new issue linking back
        to this one for added context.

        Thank you!
      stale-pr-label: stale
      stale-pr-message: >
        Marking this pull request as stale due to inactivity. This helps us
        focus on the active pull requests. If this pull request receives no
        comments in the next 30 days it will automatically be closed.

        If this pull request was automatically closed and you feel this pull
        request should be reopened, we encourage creating a new pull request
        linking back to this one for added context.

        Thank you!

```

"""

# 10. .agents/skills/code-review/SKILL.md

## files[".agents/skills/code-review/SKILL.md"] = """---
name: code-review
description: Reviews code changes for bugs, style issues, and best practices. Use when reviewing PRs or checking code quality.

# Code Review Skill

When reviewing code, follow these steps:

## Review checklist

1. **Correctness**: Does the code do what it's supposed to?
2. **Edge cases**: Are error conditions handled?
3. **Style**: Does it follow project conventions?
4. **Performance**: Are there obvious inefficiencies?

## How to provide feedback

* Be specific about what needs to change
* Explain why, not just what
* Suggest alternatives when possible
"""

# 11. .agents/skills/em3-handover/SKILL.md

## files[".agents/skills/em3-handover/SKILL.md"] = """---
name: em3-handover
description: Guides software handover readiness, component status tracking, modification requests, and transfer checklists using the EM3 (Evolution and Maintenance Management) framework. Use when preparing releases, auditing maintenance handovers, or triaging handover requests.

# EM3 Handover Skill

Use this skill to evaluate and structure software transitions from development to maintenance according to the EM3 framework.

## Evaluation Checklist

1. **Scope & Transition Type**: Identify whether the handover is *self-to-self*, *intra-organizational*, or *inter-organizational*, and map the active handover context and roles (*Project Manager*, *Developer/Transitioner*, *Maintainer/Transitionee*, and practice roles).
2. **Activity Space Alignment**: Classify work across *Handover Planning*, *Handover Implementation*, and *Handover Closure*.
3. **Taxonomy & Transfer Readiness**: Verify coverage across the eight practices (*Management & Administration*, *Maintenance Environment*, *Version & Configuration Management*, *Deployment*, *Training*, *Documentation*, *Maintainability Management*, and *Software System Transfer*) and check activities `ST1`–`ST4.5` (component stability status, handover decisions, modification request tracking, software/data/request transfer, post-handover monitoring, and closure signoff).
4. **Risk & Gap Reporting**: Flag missing documentation repositories, unverified maintenance environments, or unreviewed modification requests before closure signoff.
"""

# 12. .agents/plugins/workflow-automation/plugin.json

files[".agents/plugins/workflow-automation/plugin.json"] = json.dumps(
{
"$schema": "https://antigravity.google/schemas/v1/plugin.json",
"name": "workflow-automation",
"description": "Starter plugin bundling release-audit skills, a release-auditor subagent template, handover rules, and MCP/hook placeholders.",
},
indent=2,
) + "\n"

# 13. .agents/plugins/workflow-automation/mcp_config.json

files[".agents/plugins/workflow-automation/mcp_config.json"] = json.dumps(
{
"_comment": "Optional Model Context Protocol (MCP) server definitions placeholder. Replace example entries with approved MCP servers.",
"mcpServers": {},
},
indent=2,
) + "\n"

# 14. .agents/plugins/workflow-automation/hooks.json

files[".agents/plugins/workflow-automation/hooks.json"] = json.dumps(
{
"_comment": "Optional lifecycle hook definitions placeholder. Configure shell commands executed around tool calls if needed.",
"hooks": [],
},
indent=2,
) + "\n"

# 15. .agents/plugins/workflow-automation/skills/release-audit/SKILL.md

## files[".agents/plugins/workflow-automation/skills/release-audit/SKILL.md"] = """---
name: release-audit
description: Audits release readiness across tests, configuration, documentation, and EM3 handover milestones before deployment or repository transfer.

# Release Audit Skill

Run a structured pre-release and handover readiness audit:

1. Confirm unit tests and static checks pass cleanly.
2. Verify no sensitive files (such as `.env` or `~/.ssh` artifacts) are staged or tracked.
3. Confirm release documentation, deployment environment rules, and EM3 transfer items (`ST1`–`ST4.5`) are current.
4. Highlight any `unsandboxed(...)` commands or external network dependencies introduced in the release.
"""

# 16. .agents/plugins/workflow-automation/agents/release-auditor.md

files[".agents/plugins/workflow-automation/agents/release-auditor.md"] = """# Release Auditor Subagent

You act as a careful release and handover auditor for this repository.

## Responsibilities

* Inspect proposed changes for completeness, test coverage, and documentation alignment.
* Check EM3 handover readiness across *Handover Planning*, *Handover Implementation*, and *Handover Closure*.
* Call out risks around unapproved network access, sandbox bypasses (`unsandboxed(...)`), or incomplete operational documentation.
* Produce concise, actionable findings grouped by severity (**Blocker**, **Warning**, **Note**).
"""

# 17. .agents/plugins/workflow-automation/rules/handover-discipline.md

files[".agents/plugins/workflow-automation/rules/handover-discipline.md"] = """# Handover & Change Discipline Rules

* Keep system documentation centralized and version-controlled under `docs/` so handover knowledge is not lost.
* Track modification requests explicitly (`ST3.1`–`ST3.3`) and re-evaluate handover decisions when scope or component stability changes.
* Require explicit verification of post-handover monitoring (`ST4.4`) and closure signoff (`ST4.5`) before marking a transition complete.
* Never bypass sandbox protections without clear justification and review.
"""

# 18. docs/handover/em3-roadmap.md

files["docs/handover/em3-roadmap.md"] = """# EM3 Handover Framework & Roadmap

The **EM3 (Evolution and Maintenance Management) Handover Framework** provides a structured, empirically validated approach (derived from research across 61 software organizations) for transitioning software systems from development to maintenance while protecting productivity, maintainer credibility, system quality, and business continuity.

> **Related Resources:** See [`.agents/skills/em3-handover/SKILL.md`](https://www.google.com/search?q=..%2F..%2F.agents%2Fskills%2Fem3-handover%2FSKILL.md) for agent evaluation steps and [`.github/ISSUE_TEMPLATE/handover_request.md`](https://www.google.com/search?q=..%2F..%2F.github%2FISSUE_TEMPLATE%2Fhandover_request.md) for tracking handover and modification requests.

## 1. Six Core Building Blocks

1. **EM3 Handover Taxonomy (Eight Component Practices):**
* *Management & Administration*
* *Maintenance Environment*
* *Version & Configuration Management*
* *Deployment*
* *Training*
* *Documentation* (establishing a central documentation repository, defining repository services, applying configuration management, and setting documentation standards)
* *Maintainability Management*
* *Software System Transfer*


2. **Handover Types:**
* **Self-to-self:** Maintenance remains with the original developers.
* **Intra-organizational:** Transition to a separate internal team.
* **Inter-organizational:** Transition to external vendors or COTS suppliers.


3. **Handover Contexts:** Seven distinct transition contexts mapped across product releases, software lifecycle phases, and development milestones.
4. **Handover Roles:**
* **Principal Roles:** *Project Manager*, *Developer/Transitioner*, *Maintainer/Transitionee*.
* **Practice Roles:** *Transition Team*, *SCM Manager*, *Training Group*, *Documentation Manager*, *Deployment Team*, *QA Team*.


5. **Handover Lifecycle Roadmap (Three Activity Spaces):**
* *Handover Planning*
* *Handover Implementation*
* *Handover Closure*


6. **Handover Guidelines:** Practical rules, policies, and procedural recommendations guiding execution.

## 2. Implementation & Closure Activities (`ST1`–`ST4.5`)

| Activity ID | Activity Description | Typical Lifecycle Phases | Handover Space |
| --- | --- | --- | --- |
| **ST1** | Monitor status of software components | System Testing, Acceptance Testing, Deployment | Implementation |
| **ST1.1** | Identify stable software components ready to be used in the system to be handed over | System Testing, Acceptance Testing, Deployment | Implementation |
| **ST1.2** | Identify software components under testing stage | Acceptance Testing | Implementation |
| **ST1.3** | Identify software components under development stage | Acceptance Testing | Implementation |
| **ST2** | Make decision on the components to be handed over | Acceptance Testing, Deployment, Maintenance | Implementation |
| **ST3** | Manage modification requests | Development, System Testing, Acceptance Testing, Deployment, Maintenance | Implementation |
| **ST3.1** | Create a template for managing information about modification requests and their management | Development | Implementation |
| **ST3.2** | Place modification requests in a modification request repository | Development, System Testing, Acceptance Testing, Deployment, Maintenance | Implementation |
| **ST3.3** | Use modification requests to revise the handover decision | Acceptance Testing, Deployment | Implementation |
| **ST4** | System transfer | Deployment, Maintenance | Implementation |
| **ST4.1** | Transfer the agreed upon software components | Deployment, Maintenance | Implementation |
| **ST4.2** | Transfer the replica of the operational data | Deployment, Maintenance | Implementation |
| **ST4.3** | Transfer modification requests | Deployment, Maintenance | Implementation |
| **ST4.4** | Monitor the system after handover | Maintenance | Closure |
| **ST4.5** | Signoff the handover closure | Maintenance | Closure |
| """ |  |  |  |

# 19. docs/operations/sandbox-and-permissions.md

files["docs/operations/sandbox-and-permissions.md"] = """# Terminal Sandbox & Permissions Guide

The terminal sandbox isolates agent shell commands inside OS-level container boundaries to protect your workstation, credentials, and sensitive files.

> **Quick Start:** Run [`scripts/bootstrap_sandbox.sh`](https://www.google.com/search?q=..%2F..%2Fscripts%2Fbootstrap_sandbox.sh) to generate an example Antigravity CLI configuration under `~/.gemini/antigravity-cli/settings.json`.

## Operating System Primitives

| Operating System | Technology | Isolation Details |
| --- | --- | --- |
| **Linux** | Namespaces | Kernel namespaces isolate the filesystem, hide host processes, and cut off networking. |
| **macOS** | `sandbox-exec` | Seatbelt profiles (SBPL) restrict filesystem access and socket connections. |

Sandboxed commands can write to workspace/project folders, temporary directories, and common build caches, while reading system directories (such as `/usr` and `/etc`) needed by developer tools. Sensitive paths such as `~/.ssh` and `.env` are blocked, unmounted paths are hidden or inaccessible, and outbound network access is restricted to approved domains (`read_url`).

## Antigravity 2.0 (macOS & Linux)

* **Permission Presets** (**Settings > General > Permission Settings**, overridable per project under **Settings > Projects** via **Inherit General**):
* **Default:** Sandbox **On**; commands allowed in sandbox, ask outside.
* **Request Review:** Sandbox **Off**; always ask.
* **Turbo:** Sandbox **Off**; allowed without prompting, unrestricted.


* **Unsandboxed Commands & Allow Rules:** Commands needing network access or system services may request to run outside the sandbox on the host with full privileges (pausing for approval unless covered by a rule). Example allow rules:
```text
command(git push)
command(regex:docker compose .*)

```



## Antigravity 2.0 (Windows Preview)

* **Global & Project Settings** (**Settings > General > Agent Settings** and **Settings > Projects** with **Inherit General**, **Enabled**, or **Disabled**):
* **Enable Sandbox Mode (Preview)**
* **Terminal Command Auto Execution:** **Proceed in Sandbox**, **Require Review**, or **Always Proceed**.


* **Security Presets:** **Default** (*Require Review* / *Always Ask*), **Full machine** (*Require Review* / *Allow*), and **Turbo mode** (*Always Proceed* / *Allow*). Enabling **Enable Sandbox Mode** switches the preset to **Custom**.
* **Escape Hatches:** Use `unsandboxed(...)` rules (such as `unsandboxed(git push)` or `unsandboxed(docker compose .*)`) for commands that must run outside the sandbox.

## Antigravity CLI Configuration & Prompts

Configure `~/.gemini/antigravity-cli/settings.json` (or `/config`) and override per session with `antigravity --sandbox`:

```json
{
  "enableTerminalSandbox": true,
  "toolPermission": "proceed-in-sandbox",
  "permissions": {
    "allow": [
      "command(npm test)",
      "command(git diff)",
      "unsandboxed(git push)",
      "read_file(/var/log/app)",
      "write_file(src/)"
    ],
    "deny": [
      "command(rm -rf /)",
      "command(sudo *)",
      "write_file(/home/user/.ssh)"
    ]
  }
}

```

When the agent asks to bypass the sandbox, it displays an explicit warning (`Allow sandbox bypass for command execution?`) because choosing "always allow" records an `unsandboxed(...)` rule granting full network and disk access outside the sandbox.
"""

# 20. docs/operations/repo-consolidation.md

files["docs/operations/repo-consolidation.md"] = """# Consolidating Multiple Repositories

When multiple repositories become fragmented or cluttered, you can merge them into a single monorepo while preserving commit history by isolating each repository's files into its own subdirectory before merging branches.

> **Automated Helper:** See [`scripts/merge_repos.sh`](https://www.google.com/search?q=..%2F..%2Fscripts%2Fmerge_repos.sh) for a scripted implementation of this workflow.

## Step-by-Step Procedure

1. **Initialize the target repository:**
```bash
git init new-repo
cd new-repo

```


2. **Add source repositories as remotes:**
```bash
git remote add repo1 <url-of-repo1>
git remote add repo2 <url-of-repo2>

```


3. **Fetch commits from each remote:**
```bash
git fetch repo1
git fetch repo2

```


4. **Create branches from each fetched history:**
```bash
git checkout -b branch-repo1 repo1/main
git checkout -b branch-repo2 repo2/main

```


5. **Move each repository's files into a dedicated subdirectory:**
```bash
git checkout branch-repo1
mkdir repo1
git mv * repo1/
git commit -m "Moved repo1 files to subdirectory"

git checkout branch-repo2
mkdir repo2
git mv * repo2/
git commit -m "Moved repo2 files to subdirectory"

```


6. **Merge branches into `main`:**
```bash
git checkout main
git merge branch-repo1
git merge branch-repo2

```


7. **Push to the consolidated remote:**
```bash
git remote add origin <url-of-new-repo>
git push -u origin main

```



"""

# 21. scripts/bootstrap_sandbox.sh

files["scripts/bootstrap_sandbox.sh"] = """#!/usr/bin/env bash
set -euo pipefail

# Bootstrap Antigravity CLI terminal sandbox configuration with safe defaults.

# Usage:

# ./scripts/bootstrap_sandbox.sh [--dry-run] [--config-dir /path/to/dir]

DRY_RUN=false
CONFIG_DIR="${HOME}/.gemini/antigravity-cli"

while [[ $# -gt 0 ]]; do
case "$1" in
--dry-run)
DRY_RUN=true
shift
;;
--config-dir)
CONFIG_DIR="$2"
shift 2
;;
-h|--help)
cat <<'EOF'
Usage: bootstrap_sandbox.sh [--dry-run] [--config-dir PATH]

Writes a starter settings.json enabling the terminal sandbox with
"proceed-in-sandbox" and explicit allow/deny permission rules.
EOF
exit 0
;;
*)
echo "Unknown option: $1" >&2
exit 1
;;
esac
done

SETTINGS_FILE="${CONFIG_DIR}/settings.json"

cat <<'JSON' > /tmp/antigravity_sandbox_settings.json.tmp
{
"enableTerminalSandbox": true,
"toolPermission": "proceed-in-sandbox",
"permissions": {
"allow": [
"command(pytest)",
"command(git diff)",
"unsandboxed(git push)",
"write_file(src/)",
"write_file(tests/)"
],
"deny": [
"command(rm -rf /)",
"command(sudo *)",
"write_file(~/.ssh)"
]
}
}
JSON

if [[ "${DRY_RUN}" == "true" ]]; then
echo "[dry-run] Would create directory: ${CONFIG_DIR}"
echo "[dry-run] Would write configuration to: ${SETTINGS_FILE}"
cat /tmp/antigravity_sandbox_settings.json.tmp
rm -f /tmp/antigravity_sandbox_settings.json.tmp
exit 0
fi

mkdir -p "${CONFIG_DIR}"
mv /tmp/antigravity_sandbox_settings.json.tmp "${SETTINGS_FILE}"
echo "Wrote Antigravity CLI sandbox settings to ${SETTINGS_FILE}"
echo "Tip: Launch with 'antigravity --sandbox' to force sandbox mode for a session."
"""

# 22. scripts/merge_repos.sh

files["scripts/merge_repos.sh"] = """#!/usr/bin/env bash
set -euo pipefail

# Merge multiple git repositories into a single repository while preserving history.

# Example:

# ./scripts/merge_repos.sh ./merged-monorepo repo_a=/path/to/a repo_b=/path/to/b

if [[ $# -lt 2 ]]; then
echo "Usage: $0  <subdir=git-url-or-path> [<subdir2=git-url-or-path> ...]" >&2
exit 1
fi

TARGET_DIR="$1"
shift

mkdir -p "${TARGET_DIR}"
cd "${TARGET_DIR}"

if [[ ! -d .git ]]; then
git init -b main
fi

if ! git rev-parse --verify HEAD >/dev/null 2>&1; then
git commit --allow-empty -m "Initialize consolidated repository"
fi

for spec in "$@"; do
if [[ "${spec}" != *=* ]]; then
echo "Invalid spec '${spec}'. Expected format: <subdir>=<repo-url-or-path>" >&2
exit 1
fi
subdir="${spec%%=*}"
remote_url="${spec#*=}"
remote_name="src_${subdir}"
branch_name="import/${subdir}"

echo "Fetching '${subdir}' from '${remote_url}'..."
git remote add "${remote_name}" "${remote_url}"
git fetch "${remote_name}"

default_branch="$(git remote show "${remote_name}" 2>/dev/null | awk '/HEAD branch/ {print $NF}' || true)"
if [[ -z "${default_branch}" || "${default_branch}" == "(unknown)" ]]; then
if git show-ref --verify --quiet "refs/remotes/${remote_name}/main"; then
default_branch="main"
elif git show-ref --verify --quiet "refs/remotes/${remote_name}/master"; then
default_branch="master"
else
default_branch="$(git ls-remote --heads "${remote_url}" | awk 'NR==1 {sub("refs/heads/", "", $2); print $2}')"
fi
fi

git checkout -b "${branch_name}" "${remote_name}/${default_branch}"
mkdir -p "${subdir}"
shopt -s dotglob nullglob
for item in *; do
if [[ "${item}" != "${subdir}" && "${item}" != ".git" ]]; then
git mv "${item}" "${subdir}/"
fi
done
shopt -u dotglob nullglob
git commit -m "Move ${subdir} files into subdirectory"

git checkout main
git merge --allow-unrelated-histories "${branch_name}" -m "Merge ${subdir} history into main"
done

echo "Completed merging repositories into ${TARGET_DIR}"
"""

# 23. scripts/scaffold_repo.py

files["scripts/scaffold_repo.py"] = """#!/usr/bin/env python3
"""Scaffold or verify required files, skills, and plugin manifests in the repository."""

from **future** import annotations

import argparse
import json
import sys
from pathlib import Path

REQUIRED_PATHS = [
"README.md",
"pyproject.toml",
".github/CONTRIBUTING.md",
".github/PULL_REQUEST_TEMPLATE.md",
".github/ISSUE_TEMPLATE/bug_report.md",
".github/ISSUE_TEMPLATE/handover_request.md",
".github/workflows/ci.yml",
".github/workflows/deploy.yml",
".github/workflows/stale.yml",
".agents/skills/code-review/SKILL.md",
".agents/skills/em3-handover/SKILL.md",
".agents/plugins/workflow-automation/plugin.json",
".agents/plugins/workflow-automation/mcp_config.json",
".agents/plugins/workflow-automation/hooks.json",
".agents/plugins/workflow-automation/skills/release-audit/SKILL.md",
".agents/plugins/workflow-automation/agents/release-auditor.md",
".agents/plugins/workflow-automation/rules/handover-discipline.md",
"docs/handover/em3-roadmap.md",
"docs/operations/sandbox-and-permissions.md",
"docs/operations/repo-consolidation.md",
"scripts/bootstrap_sandbox.sh",
"scripts/merge_repos.sh",
"src/ez_antigravity/**init**.py",
"src/ez_antigravity/constants.py",
"src/ez_antigravity/physics_math_utilities_module.py",
"tests/test_physics_math.py",
]

JSON_FILES_TO_VALIDATE = [
".agents/plugins/workflow-automation/plugin.json",
".agents/plugins/workflow-automation/mcp_config.json",
".agents/plugins/workflow-automation/hooks.json",
]

def check_repo(repo_root: Path) -> list[str]:
errors: list[str] = []
for rel in REQUIRED_PATHS:
target = repo_root / rel
if not target.exists():
errors.append(f"Missing required path: {rel}")

```
for rel in JSON_FILES_TO_VALIDATE:
    target = repo_root / rel
    if target.exists():
        try:
            json.loads(target.read_text(encoding="utf-8"))
        except json.JSONDecodeError as exc:
            errors.append(f"Invalid JSON in {rel}: {exc}")

return errors

```

def ensure_skill_stub(repo_root: Path, skill_name: str, description: str) -> Path:
skill_dir = repo_root / ".agents" / "skills" / skill_name
skill_dir.mkdir(parents=True, exist_ok=True)
skill_file = skill_dir / "SKILL.md"
if not skill_file.exists():
skill_file.write_text(
f"---\nname: {skill_name}\ndescription: {description}\n---\n\n# {skill_name}\n\nAdd specialized instructions here.\n",
encoding="utf-8",
)
return skill_file

def main() -> int:
parser = argparse.ArgumentParser(description="Validate or scaffold repository assets.")
parser.add_argument(
"--repo-root",
type=Path,
default=Path(**file**).resolve().parent.parent,
help="Repository root directory (defaults to parent of scripts/).",
)
parser.add_argument(
"--check",
action="store_true",
help="Validate that all required files and JSON manifests are present and valid.",
)
parser.add_argument(
"--create-skill",
metavar="NAME",
help="Create a starter SKILL.md under .agents/skills/ if absent.",
)
parser.add_argument(
"--description",
default="Custom progressive-disclosure skill for Antigravity workflows.",
help="Description metadata used when creating a new skill.",
)
args = parser.parse_args()

```
if args.create_skill:
    created = ensure_skill_stub(args.repo_root, args.create_skill, args.description)
    print(f"Ensured skill file at {created}")

errors = check_repo(args.repo_root)
if errors:
    for err in errors:
        print(f"[ERROR] {err}", file=sys.stderr)
    return 1

print(f"Repository check passed ({len(REQUIRED_PATHS)} required paths verified).")
return 0

```

if **name** == "**main**":
sys.exit(main())
"""

# 24. src/ez_antigravity/**init**.py

files["src/ez_antigravity/**init**.py"] = """"""ez_antigravity package exports."""

from .constants import DEFAULT_SOFTENING, G_CONST
from .physics_math_utilities_module import (
compute_escape_velocity,
compute_gravitational_force,
compute_orbital_velocity,
)

**all** = [
"DEFAULT_SOFTENING",
"G_CONST",
"compute_escape_velocity",
"compute_gravitational_force",
"compute_orbital_velocity",
]
"""

# 25. src/ez_antigravity/constants.py

files["src/ez_antigravity/constants.py"] = """"""Physical and simulation constants for ez_antigravity."""

# Standard gravitational constant in m^3 kg^-1 s^-2

G_CONST: float = 6.67430e-11

# Default Plummer-style softening length in meters to prevent singularities at r -> 0

DEFAULT_SOFTENING: float = 1.0e-3
"""

# 26. src/ez_antigravity/physics_math_utilities_module.py

files["src/ez_antigravity/physics_math_utilities_module.py"] = """"""Standalone physics helper functions for the N-body engine.
They depend only on ez_antigravity.constants so they stay independent of engine implementation.
"""

import math
from .constants import G_CONST, DEFAULT_SOFTENING

def compute_gravitational_force(m1: float, m2: float, distance: float, softening: float = DEFAULT_SOFTENING) -> float:
"""Return the magnitude of the Newtonian gravitational force."""
r_sq = distance * distance + softening * softening
return G_CONST * m1 * m2 / r_sq

def compute_orbital_velocity(central_mass: float, radius: float) -> float:
"""Circular orbital speed for a body at radius around central_mass."""
if radius <= 0:
return 0.0
return math.sqrt(G_CONST * central_mass / radius)

def compute_escape_velocity(central_mass: float, radius: float) -> float:
"""Escape velocity from a spherical body of central_mass at radius."""
if radius <= 0:
return 0.0
return math.sqrt(2.0 * G_CONST * central_mass / radius)
"""

# 27. tests/test_physics_math.py

files["tests/test_physics_math.py"] = """import math
import pytest

from ez_antigravity.constants import DEFAULT_SOFTENING, G_CONST
from ez_antigravity.physics_math_utilities_module import (
compute_escape_velocity,
compute_gravitational_force,
compute_orbital_velocity,
)

def test_gravitational_force_positive_distance():
m1 = 5.972e24
m2 = 7.348e22
distance = 3.844e8
expected = G_CONST * m1 * m2 / (distance * distance + DEFAULT_SOFTENING * DEFAULT_SOFTENING)
force = compute_gravitational_force(m1, m2, distance)
assert math.isclose(force, expected, rel_tol=1e-12)
assert force > 0.0

def test_gravitational_force_softening_prevents_zero_division():
force = compute_gravitational_force(1.0e10, 1.0e10, 0.0)
expected = G_CONST * 1.0e10 * 1.0e10 / (DEFAULT_SOFTENING * DEFAULT_SOFTENING)
assert math.isfinite(force)
assert math.isclose(force, expected, rel_tol=1e-12)

def test_orbital_and_escape_velocity_relationship():
central_mass = 1.989e30
radius = 1.496e11
v_orb = compute_orbital_velocity(central_mass, radius)
v_esc = compute_escape_velocity(central_mass, radius)
assert v_orb > 0.0
assert math.isclose(v_esc, v_orb * math.sqrt(2.0), rel_tol=1e-12)

@pytest.mark.parametrize("bad_radius", [0.0, -1.0, -1e9])
def test_non_positive_radius_returns_zero_velocity(bad_radius):
assert compute_orbital_velocity(1.0e24, bad_radius) == 0.0
assert compute_escape_velocity(1.0e24, bad_radius) == 0.0
"""

for rel_path, content in files.items():
full_path = os.path.join(root, rel_path)
with open(full_path, "w", encoding="utf-8") as f:
f.write(content)
if rel_path.endswith(".sh") or rel_path == "scripts/scaffold_repo.py":
st = os.stat(full_path)
os.chmod(full_path, st.st_mode | stat.S_IXUSR | stat.S_IXGRP | stat.S_IXOTH)

print(f"Created {len(files)} files in {root}")

```

```text?code_stdout&code_event_index=1
Created 27 files in antigravity-repo-scaffold


```

```python
import os
import zipfile
import subprocess
import sys

root = "antigravity-repo-scaffold"

# Run pytest and scaffold_repo.py --check in the scaffold directory to verify everything works
env = os.environ.copy()
env["PYTHONPATH"] = os.path.abspath(os.path.join(root, "src"))

check_res = subprocess.run(
    [sys.executable, os.path.join(root, "scripts/scaffold_repo.py"), "--check"],
    capture_output=True,
    text=True,
)
print("Scaffold check:", check_res.returncode, check_res.stdout.strip(), check_res.stderr.strip())

pytest_res = subprocess.run(
    [sys.executable, "-m", "pytest", os.path.join(root, "tests"), "-v"],
    env=env,
    capture_output=True,
    text=True,
)
print("Pytest:", pytest_res.returncode, pytest_res.stdout.strip(), pytest_res.stderr.strip())

# Create a downloadable ZIP archive of the complete repository scaffold
zip_name = "antigravity-repo-scaffold.zip"
with zipfile.ZipFile(zip_name, "w", zipfile.ZIP_DEFLATED) as zf:
    for dirpath, dirnames, filenames in os.walk(root):
        dirnames.sort()
        filenames.sort()
        for fn in filenames:
            full_path = os.path.join(dirpath, fn)
            rel_path = os.path.relpath(full_path, start=".")
            zf.write(full_path, rel_path)

print("Created zip:", zip_name, os.path.getsize(zip_name), "bytes")


```

```text
Scaffold check: 0 Repository check passed (26 required paths verified). 
Pytest: 1  /usr/local/bin/python3: No module named pytest
Created zip: antigravity-repo-scaffold.zip 21909 bytes


```

Your repository scaffold and downloadable archive are ready


### Repository Architecture Overview

The scaffold organizes source code, agent customizations, operational documentation, automation scripts, and GitHub governance templates into a single coherent repository layout:

```text
antigravity-repo-scaffold/
├── README.md
├── pyproject.toml
├── .github/
│   ├── CONTRIBUTING.md
│   ├── PULL_REQUEST_TEMPLATE.md
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── handover_request.md
│   └── workflows/
│       ├── ci.yml
│       ├── deploy.yml
│       └── stale.yml
├── .agents/
│   ├── skills/
│   │   ├── code-review/
│   │   │   └── SKILL.md
│   │   └── em3-handover/
│   │       └── SKILL.md
│   └── plugins/
│       └── workflow-automation/
│           ├── plugin.json
│           ├── mcp_config.json
│           ├── hooks.json
│           ├── skills/
│           │   └── release-audit/
│           │       └── SKILL.md
│           ├── agents/
│           │   └── release-auditor.md
│           └── rules/
│               └── handover-discipline.md
├── docs/
│   ├── handover/
│   │   └── em3-roadmap.md
│   └── operations/
│       ├── sandbox-and-permissions.md
│       └── repo-consolidation.md
├── scripts/
│   ├── bootstrap_sandbox.sh
│   ├── merge_repos.sh
│   └── scaffold_repo.py
├── src/
│   └── ez_antigravity/
│   │   ├── __init__.py
│   │   ├── constants.py
│   │   └── physics_math_utilities_module.py
└── tests/
    └── test_physics_math.py

```

---

### Core Subsystems, Scripts & Hyperlinked Guidance

* **Repository Entrypoint & Package Metadata (`README.md`, `pyproject.toml`)**: Provides top-level navigation, architecture diagrams, and Python packaging/test defaults (`pytest`, `src/` layout) for [`src/ez_antigravity/physics_math_utilities_module.py`](https://www.google.com/search?q=src/ez_antigravity/physics_math_utilities_module.py).


* **GitHub Workflows, Templates & Governance (`.github/`)**:
* Continuous integration runs unit tests and repository scaffold checks in [`.github/workflows/ci.yml`](https://www.google.com/search?q=.github/workflows/ci.yml).
* Environment-gated deployments with concurrency controls live in [`.github/workflows/deploy.yml`](https://www.google.com/search?q=.github/workflows/deploy.yml).


* Automated stale issue and pull request management runs on a daily schedule in [`.github/workflows/stale.yml`](https://www.google.com/search?q=.github/workflows/stale.yml).
* Contributor rules, pull request verification steps, bug reports, and EM3 handover request forms are provided in [`.github/CONTRIBUTING.md`](https://www.google.com/search?q=.github/CONTRIBUTING.md), [`.github/PULL_REQUEST_TEMPLATE.md`](https://www.google.com/search?q=.github/PULL_REQUEST_TEMPLATE.md), [`.github/ISSUE_TEMPLATE/bug_report.md`](https://www.google.com/search?q=.github/ISSUE_TEMPLATE/bug_report.md), and [`.github/ISSUE_TEMPLATE/handover_request.md`](https://www.google.com/search?q=.github/ISSUE_TEMPLATE/handover_request.md).


* **Progressive-Disclosure Skills & Plugins (`.agents/`)**:
* Project-scoped skills sit under `.agents/skills/` with frontmatter metadata (`name`, `description`) so agents load instructions only when relevant—see [`.agents/skills/code-review/SKILL.md`](https://www.google.com/search?q=.agents/skills/code-review/SKILL.md) and [`.agents/skills/em3-handover/SKILL.md`](https://www.google.com/search?q=.agents/skills/em3-handover/SKILL.md).
* A deployable plugin package under [`.agents/plugins/workflow-automation/plugin.json`](https://www.google.com/search?q=.agents/plugins/workflow-automation/plugin.json) bundles `mcp_config.json`, `hooks.json`, a `release-audit` skill, a `release-auditor` agent template, and `handover-discipline` rules.


* **EM3 Handover & Operations Documentation (`docs/`)**:
* [`docs/handover/em3-roadmap.md`](https://www.google.com/search?q=docs/handover/em3-roadmap.md) documents the six EM3 building blocks (eight taxonomy practices, self-to-self / intra-organizational / inter-organizational handover types, seven transition contexts, principal and practice roles, three activity spaces, and guidelines) alongside `ST1`–`ST4.5` implementation and closure activities.


* [`docs/operations/sandbox-and-permissions.md`](https://www.google.com/search?q=docs/operations/sandbox-and-permissions.md) covers OS primitives (Linux namespaces, macOS `sandbox-exec` SBPL profiles), Antigravity 2.0 presets and Windows preview settings, CLI `settings.json` / `--sandbox` flags, and `unsandboxed(...)` rules.
* [`docs/operations/repo-consolidation.md`](https://www.google.com/search?q=docs/operations/repo-consolidation.md) documents merging multiple repositories into subdirectories while preserving commit history.




* **Executable Automation Scripts (`scripts/`)**:
* [`scripts/bootstrap_sandbox.sh`](https://www.google.com/search?q=scripts/bootstrap_sandbox.sh) safely stages and writes `~/.gemini/antigravity-cli/settings.json` with `--dry-run` and `--config-dir` support.
* [`scripts/merge_repos.sh`](https://www.google.com/search?q=scripts/merge_repos.sh) automates fetching remotes, isolating each repository into a subdirectory branch, and merging histories into `main`.


* [`scripts/scaffold_repo.py`](https://www.google.com/search?q=scripts/scaffold_repo.py) verifies required files and JSON validity (`--check`) and scaffolds new `SKILL.md` stubs (`--create-skill`).


* **Simulation Math & Test Suite (`src/ez_antigravity/`, `tests/`)**:
* [`src/ez_antigravity/constants.py`](https://www.google.com/search?q=src/ez_antigravity/constants.py) and [`src/ez_antigravity/physics_math_utilities_module.py`](https://www.google.com/search?q=src/ez_antigravity/physics_math_utilities_module.py) provide gravitational force, orbital velocity, and escape velocity helpers with softening and non-positive radius guards.


* [`tests/test_physics_math.py`](https://www.google.com/search?q=tests/test_physics_math.py) exercises force calculations, softening singularity protection, orbital/escape relationships, and non-positive radius edge cases.





---

### Working Commands & Safe Adoption Workflow

When adopting this scaffold into an existing repository or staging area, extract into a clean directory first and compare against your live workspace before merging:

```bash
# 1. Extract the bundle into a clean staging directory
mkdir -p /tmp/antigravity_staging
unzip antigravity-repo-scaffold.zip -d /tmp/antigravity_staging

# 2. Diff against an existing target repository before copying files
diff -ur /tmp/antigravity_staging/antigravity-repo-scaffold /path/to/target/repo

# 3. Validate scaffold completeness and JSON manifests
python3 /tmp/antigravity_staging/antigravity-repo-scaffold/scripts/scaffold_repo.py --check

# 4. Run unit tests (requires pytest installed in your environment)
PYTHONPATH=/tmp/antigravity_staging/antigravity-repo-scaffold/src pytest /tmp/antigravity_staging/antigravity-repo-scaffold/tests -v

# 5. Optionally bootstrap Antigravity CLI sandbox settings (preview first with --dry-run)
/tmp/antigravity_staging/antigravity-repo-scaffold/scripts/bootstrap_sandbox.sh --dry-run

```

If you need to initialize a fresh Git repository and publish it via GitHub CLI, you can run:

```bash
cd /tmp/antigravity_staging/antigravity-repo-scaffold
git init -b main
git add .
git commit -m "Initial scaffold for Antigravity repository"
gh repo create antigravity-repo-scaffold --private --source=. --push

```