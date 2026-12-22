---
type: CommandRun
title: Check log reveals multiple lint failures
description: sed -n '575,600p' /tmp/check.log in Hermes agent directory
resource: agentmemory://observation/obs_mwgyn06s_1cefddd6d085
tags: ["linting / static analysis", "subprocess.run check argument", "install root detection", "commandrun"]
timestamp: 2026-11-14T22:11:23.952300+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 5
confidence: 1
---
# Summary

Running sed on /tmp/check.log displayed the tail of a validation report showing four failing checks in the Hermes agent repository: /tmp literal paths, install-root lint violations, forbidden profile export archives, and a ruff PLW1510 subprocess check warning. These indicate the repo is not yet clean for commit or CI and require remediation before merging.

## Facts
- 561 literal /tmp paths flagged; resolve via hermes_constants.get_scratch_dir(), $TMPDIR, tempfile, or mark with `no-tmp: ok — <why>`
- install-root check failed: gateway/run.py (line 1) and hermes_cli/kanban_db_dispatch.py (line 1) flagged as new install-root sites; use hermes_cli._startup_fast.project_root_str()
- profile-archives failed: tar.gz archives found in .cache/desktop-inputs and .kilo/worktrees; forbidden in source and Docker build contexts
- ruff PLW1510 failure: subprocess.run without explicit check argument at gateway/run.py:2911

## Concepts
- linting / static analysis
- subprocess.run check argument
- install root detection

## Files
- `/tmp/check.log`
- `gateway/run.py`
- `hermes_cli/kanban_db_dispatch.py`
- `scripts/check_no_tmp_literals.py`
- `scripts/install_root_lint.py`

_Importance: 5 · Confidence: 1_
