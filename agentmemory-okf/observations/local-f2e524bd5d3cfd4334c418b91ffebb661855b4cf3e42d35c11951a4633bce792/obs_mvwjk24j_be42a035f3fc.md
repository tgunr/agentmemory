---
type: discovery
title: Inspect /projects command implementation
description: Analyzing backend logic and frontend registry for project switching
resource: agentmemory://observation/obs_mvwjk24j_be42a035f3fc
tags: ["slash commands", "project management", "session management", "command registry", "asyncio.to_thread", "discovery"]
timestamp: 2026-10-31T15:13:48.733630+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 5
confidence: 1
---
# Summary

The user searched for the implementation details of the /projects slash command. The search revealed the Python backend handler that manages project listing and active project selection, as well as the TypeScript frontend registry entry.

## Facts
- The `/projects` command is implemented in `gateway/slash_commands_session.py` via `_handle_projects_command`.
- Backend uses `hermes_cli.projects_db` for database access and `hermes_cli.projects_switch` for logic.
- Command logic lists projects or switches the active project based on a provided token.
- Frontend registry in `ui-tui/src/app/slash/registry.ts` imports `projectsCommands` from `./commands/projects.js`.
- Session folders are considered "frozen" into the launch policy; switching requires actions in the TUI/Desktop.

## Concepts
- slash commands
- project management
- session management
- command registry
- asyncio.to_thread

## Files
- `gateway/slash_commands_session.py`
- `ui-tui/src/app/slash/registry.ts`

_Importance: 5 · Confidence: 1_
