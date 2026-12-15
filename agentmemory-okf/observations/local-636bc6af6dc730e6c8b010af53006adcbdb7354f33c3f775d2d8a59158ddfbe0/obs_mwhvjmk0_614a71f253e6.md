---
type: CommandRun
title: Apply git stash
description: Restoring local changes via git stash apply
resource: agentmemory://observation/obs_mwhvjmk0_614a71f253e6
tags: ["git stash", "auto-merging", "version control", "commandrun"]
timestamp: 2026-11-15T13:32:33.628610+00:00
source: agentmemory
session_id: local-636bc6af6dc730e6c8b010af53006adcbdb7354f33c3f775d2d8a59158ddfbe0
importance: 4
confidence: 1
---
# Summary

The agent applied a previously stashed set of changes to the working directory. Several files were auto-merged, resulting in unstaged modifications across the gateway, CLI, and test suites.

## Facts
- Command executed in /Users/davec/.hermes/hermes-agent
- Successfully applied stash@{0} with auto-merging
- Modified files: gateway/run.py, gateway/session_controls.py, hermes_cli/kanban_db_dispatch.py, locales/_keys.desktop.json, tests/tui_gateway/test_projects_rpc.py

## Concepts
- git stash
- auto-merging
- version control

## Files
- `gateway/run.py`
- `gateway/session_controls.py`
- `hermes_cli/kanban_db_dispatch.py`
- `locales/_keys.desktop.json`
- `tests/tui_gateway/test_projects_rpc.py`

_Importance: 4 · Confidence: 1_
