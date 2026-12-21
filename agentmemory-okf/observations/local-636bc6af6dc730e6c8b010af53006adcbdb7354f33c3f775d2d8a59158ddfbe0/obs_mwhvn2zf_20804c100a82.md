---
type: CommandRun
title: Locate ruff binary and check git status in hermes-agent repo
description: ruff not found in .venv/bin or repo; five files have staged modifications
resource: agentmemory://observation/obs_mwhvn2zf_20804c100a82
tags: ["ruff linter availability", "git status staged changes", "virtualenv tool paths", "commandrun"]
timestamp: 2026-11-15T13:35:14.791535+00:00
source: agentmemory
session_id: local-636bc6af6dc730e6c8b010af53006adcbdb7354f33c3f775d2d8a59158ddfbe0
importance: 3
confidence: 1
---
# Summary

The agent checked whether a ruff linter binary was available locally and inspected the working tree state. Ruff is not installed in the virtualenv, so any lint step must use another tool or install ruff first. The repo has five staged modified files spanning gateway, CLI dispatch, locale keys, and a TUI gateway test.

## Facts
- No ruff executable found at .venv/bin/ruff or anywhere within maxdepth 5 of the repo
- git status --short lists five modified files: gateway/run.py, gateway/session_controls.py, hermes_cli/kanban_db_dispatch.py, locales/_keys.desktop.json, tests/tui_gateway/test_projects_rpc.py
- All five entries show "M " in the first column, indicating staged (index) modifications
- Command exit code 0 with no errors

## Concepts
- ruff linter availability
- git status staged changes
- virtualenv tool paths

## Files
- `gateway/run.py`
- `gateway/session_controls.py`
- `hermes_cli/kanban_db_dispatch.py`
- `locales/_keys.desktop.json`
- `tests/tui_gateway/test_projects_rpc.py`

_Importance: 3 · Confidence: 1_
