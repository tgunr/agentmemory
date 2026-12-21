---
type: CommandRun
title: Verified reminders-kanban Hermes plugin is enabled
description: Ran terminal command to list Hermes plugins and inspect reminders-kanban directories
resource: agentmemory://observation/obs_mxu4c6ej_e5781ced0840
tags: ["Hermes plugin management", "reminders-kanban Apple Reminders integration", "commandrun"]
timestamp: 2026-12-19T07:51:39.115188+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

A terminal command checked the Hermes plugins list and the reminders-kanban plugin directories. The plugin is confirmed enabled at version 0.1.0-beta.8 from the community catalog, with both the plugin code directory and its SQLite-backed data directory present on the user's machine.

## Facts
- The reminders-kanban plugin is enabled, version 0.1.0-beta.8, sourced from catalog:community@eea8baea
- Plugin directory ~/.hermes/plugins/reminders-kanban exists containing __init__.py and __pycache__
- Data directory ~/.hermes/reminders-kanban contains multiple SQLite databases including agent-settings.lock, current-completion.sqlite3, delegation.sqlite3, and their lock files
- Command completed successfully with exit_code 0 and no error

## Concepts
- Hermes plugin management
- reminders-kanban Apple Reminders integration

## Files
- `~/.hermes/plugins/reminders-kanban/__init__.py`
- `~/.hermes/reminders-kanban/agent-settings.lock`
- `~/.hermes/reminders-kanban/current-completion.sqlite3`
- `~/.hermes/reminders-kanban/delegation.sqlite3`

_Importance: 4 · Confidence: 1_
