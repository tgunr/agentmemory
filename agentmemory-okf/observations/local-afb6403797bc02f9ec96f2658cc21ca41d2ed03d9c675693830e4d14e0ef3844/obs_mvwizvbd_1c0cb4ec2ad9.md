---
type: file_write
title: Implement /projects slash command in TUI
description: Wrote ui-tui/src/app/slash/commands/projects.ts (3356 bytes, verified)
resource: agentmemory://observation/obs_mvwizvbd_1c0cb4ec2ad9
tags: ["slash commands", "TUI session workspace switching", "RPC gateway call", "overlay/picker state", "Projects workspace management", "projects.db per-profile database", "file_write"]
timestamp: 2026-10-31T14:58:06.789800+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 5
confidence: 1
---
# Summary

Implemented the `/projects` TUI slash command, which opens an interactive picker on bare invocation, lists projects via the `projects.list` RPC, or moves the live session into a matched project by slug/name. The command is deliberately hosted in the TUI process rather than the slash worker because moving the live session workspace is impossible from the shadow worker.

## Facts
- File written: ui-tui/src/app/slash/commands/projects.ts, 3356 bytes, write verified (read_file called first to satisfy a guard)
- Exports `projectsCommands: SlashCommand[]` with name 'projects', aliases ['proj'], usage '[name|slug | list | pick]'
- Bare `/projects` or `/projects pick` calls patchOverlayState({ projectsPicker: true }) to open the interactive picker
- `/projects list` calls gateway RPC 'projects.list' and renders via ctx.transcript.page with projectLines(projects, activeId, cwd); empty list prints "no Projects yet — create one in the desktop sidebar, or ask the agent to project_create"
- `/projects <name|slug>` resolves target via findProject(...) then switchProject; unmatched token prints `no Project matches "<token> — /projects opens the picker`
- switchProject guards: requires ctx.sid (live session) and rejects if ctx.ui.busy, then calls moveSessionInto(ctx.gateway.gw, project, ctx.sid) and reports `✓ <name> — <cwd>` on success, rpcErrorMessage(e) on failure unless ctx.stale()
- Command runs in the TUI process, not the slash worker, because the worker is a shadow process that can list the DB but cannot move the live session's workspace
- Re-exports findProject, projectLines, projectPath from '../../../domain/projects.js'; imports rpcErrorMessage from '../../../lib/rpc.js', ProjectInfo type, patchOverlayState from '../../overlayStore.js', SlashCommand/SlashRunCtx from '../types.js'
- Per-profile projects.db backs Projects (desktop sidebar named workspaces)

## Concepts
- slash commands
- TUI session workspace switching
- RPC gateway call
- overlay/picker state
- Projects workspace management
- projects.db per-profile database

## Files
- `ui-tui/src/app/slash/commands/projects.ts`
- `ui-tui/src/domain/projects.ts`
- `ui-tui/src/lib/rpc.ts`
- `ui-tui/src/app/overlayStore.ts`
- `ui-tui/src/app/slash/types.ts`

_Importance: 5 · Confidence: 1_
