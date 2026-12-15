---
type: CommandRun
title: Verify locale key additions
description: Checking existence of specific localization keys in _keys.desktop.json
resource: agentmemory://observation/obs_mwhvjvzo_44fb06d7c84d
tags: ["localization", "i18n", "JSON schema", "commandrun"]
timestamp: 2026-11-15T13:32:45.865121+00:00
source: agentmemory
session_id: local-636bc6af6dc730e6c8b010af53006adcbdb7354f33c3f775d2d8a59158ddfbe0
importance: 4
confidence: 1
---
# Summary

The user ran a Python script to verify the contents of the desktop localization file. The check confirmed that specific project-related keys were being added/modified as part of a larger feature implementation involving the gateway and CLI.

## Facts
- locales/_keys.desktop.json is a dictionary with 2 existing keys.
- Target keys (shell.statusbar.*, sidebar.projects.*) were not initially present.
- Git diff shows 6 insertions in locales/_keys.desktop.json.
- 5 files were modified in total: gateway/run.py, gateway/session_controls.py, hermes_cli/kanban_db_dispatch.py, locales/_keys.desktop.json, and tests/tui_gateway/test_projects_rpc.py.

## Concepts
- localization
- i18n
- JSON schema

## Files
- `locales/_keys.desktop.json`
- `gateway/run.py`
- `gateway/session_controls.py`
- `hermes_cli/kanban_db_dispatch.py`
- `tests/tui_gateway/test_projects_rpc.py`

_Importance: 4 · Confidence: 1_
