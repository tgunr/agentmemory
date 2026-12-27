---
type: FileRead
title: Read projects slash command and command directory listing
description: hermes-agent TUI slash commands
resource: agentmemory://observation/obs_mvworgat_28c830fc7504
tags: ["slash commands", "TUI project switching", "shadow worker process", "gateway RPC", "fileread"]
timestamp: 2026-10-31T17:39:31.776770+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 5
confidence: 1
---
# Summary

Inspected the projects.ts slash command implementation and the full slash commands directory. The projects command manages per-profile projects.db workspaces, allowing session switching via picker or direct name/slug, and deliberately executes in the TUI rather than the shadow worker process since only the TUI can move a live session's workspace.

## Facts
- Read ui-tui/src/app/slash/commands/projects.ts (first 80 lines)
- ui-tui/src/app/slash/commands/ contains: core.ts, debug.ts, ops.ts, projects.ts, session.ts, setup.ts, subscription.ts, topup.ts, wake.ts
- /projects bare opens the interactive picker; /projects <name|slug> switches directly; /projects list prints the list
- Command runs in TUI, not slash worker, because the worker is a shadow process that cannot move the LIVE session's workspace
- Uses gateway RPC projects.list and moveSessionInto(gw, project, sid) to relocate a session
- Exports findProject, projectLines, projectPath from domain/projects.js

## Concepts
- slash commands
- TUI project switching
- shadow worker process
- gateway RPC

## Files
- `ui-tui/src/app/slash/commands/projects.ts`
- `ui-tui/src/app/slash/commands/`

_Importance: 5 · Confidence: 1_
