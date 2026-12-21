---
type: CommandRun
title: Git commit blocked by pre-commit: ruff not found
description: Staged lint and desktop i18n index fixes in hermes-agent failed Python lint hook
resource: agentmemory://observation/obs_mwhvmxfj_b3aa8d3dfab4
tags: ["git commit", "lefthook pre-commit hook", "ruff linting", "Python import probes", "desktop i18n locale keys", "pytest gateway RPC tests", "commandrun"]
timestamp: 2026-11-15T13:35:07.608566+00:00
source: agentmemory
session_id: local-636bc6af6dc730e6c8b010af53006adcbdb7354f33c3f775d2d8a59158ddfbe0
importance: 5
confidence: 1
---
# Summary

The staged changes were ready to commit but the lefthook pre-commit Python lint hook failed because the ruff executable is not installed or not on PATH in this environment. The commit never landed, leaving all five files staged; the fix is to install ruff or invoke it via an absolute path before re-committing.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent and staged gateway/run.py, gateway/session_controls.py, hermes_cli/kanban_db_dispatch.py, locales/_keys.desktop.json, tests/tui_gateway/test_projects_rpc.py before committing.
- Commit message: "chore: land stashed lint and desktop i18n index fixes".
- Commit failed (exit_code 1) because lefthook v2.2.1 pre-commit hook "lint python" failed with: sh: ruff: command not found (exit status 127).
- Other lint hooks (web, bootstrap installer, desktop app, tui, shared, tests) were skipped as no matching files.
- Hint: verify with `which ruff`; install it or use an absolute path instead of retrying the same command.
- Commit content rationale: pass check=False on hermes_cli import probes since returncode is inspected not raised; drop stale noqa on resolver refusal; register Projects archive/statusbar keys in locales/_keys.desktop.json to match en.ts; test reads cached repo labels directly from projects.db to avoid ambient profile slice.
- Because commit did not complete, git log/status output was not produced.

## Concepts
- git commit
- lefthook pre-commit hook
- ruff linting
- Python import probes
- desktop i18n locale keys
- pytest gateway RPC tests

## Files
- `gateway/run.py`
- `gateway/session_controls.py`
- `hermes_cli/kanban_db_dispatch.py`
- `locales/_keys.desktop.json`
- `tests/tui_gateway/test_projects_rpc.py`

_Importance: 5 · Confidence: 1_
