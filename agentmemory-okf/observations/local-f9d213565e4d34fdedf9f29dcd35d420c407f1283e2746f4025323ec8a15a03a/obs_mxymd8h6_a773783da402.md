---
type: CommandRun
title: Explored browser_vault and youtube references in Hermes agent
description: Post-tool-call output from execute_code running grep and inspection commands
resource: agentmemory://observation/obs_mxymd8h6_a773783da402
tags: ["browser_vault tool", "tool_search deferral", "kanban board database", "yt-dlp configuration", "commandrun"]
timestamp: 2026-12-22T11:27:26.250740+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

The agent ran a Python snippet invoking terminal to grep for browser_vault across the Hermes agent codebase and inspect kanban boards and yt-dlp config. The output confirms browser_vault is a model-facing tool implemented across inline_tool_executors.py and several browser_vault_*.py modules, with integration points in browser_use_cli.py. Kanban board inspection showed the default board is minimal while the develop board has an active SQLite database.

## Facts
- browser_vault is defined in agent/inline_tool_executors.py line 253 as _browser_vault and registered in dispatch_registry at line 393
- Vault-related tool files exist: browser_vault_context.py, browser_vault_preview.py, browser_vault_tool.py under ~/.hermes/hermes-agent/tools/
- browser_vault tool is deferred behind tool_search; only its catalog line is model-facing per browser_vault_tool.py
- browser_use_cli.py references browser_vault at lines 538, 556, and 1153 for CDP supervisor attachment and forced model-egress
- Kanban default board contains only board.json; develop board contains kanban.db with WAL/SHM files
- No youtube matches were returned from kanban board databases in the visible output

## Concepts
- browser_vault tool
- tool_search deferral
- kanban board database
- yt-dlp configuration

## Files
- `~/.hermes/hermes-agent/agent/inline_tool_executors.py`
- `~/.hermes/hermes-agent/tools/browser_vault_tool.py`
- `~/.hermes/hermes-agent/tools/browser_vault_context.py`
- `~/.hermes/hermes-agent/tools/browser_vault_preview.py`
- `~/.hermes/hermes-agent/tools/browser_use_cli.py`
- `~/.hermes/kanban/boards/default/board.json`
- `~/.hermes/kanban/boards/develop/kanban.db`

_Importance: 5 · Confidence: 1_
