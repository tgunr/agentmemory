---
type: Error
title: write_file refused overwriting projects.ts (file not read first)
description: Attempt to create TUI /projects slash command failed; also KeyError 'lint' in wrapper
resource: agentmemory://observation/obs_mvwizkt3_7457a2d5fe0d
tags: ["TUI slash commands", "write_file safety guard requiring prior read", "Projects workspace switching", "RPC projects.list", "overlay state patching", "shadow process vs live session", "error"]
timestamp: 2026-10-31T14:57:53.172843+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 3
confidence: 1
---
# Summary

The agent tried to overwrite an existing TUI slash-command module with a full `/projects` implementation, but write_file's safety guard blocked the overwrite because the file's full current content had not been read in this task. The wrapper then crashed with KeyError: 'lint' since the refused write result lacked that key. Next step is to read ui-tui/src/app/slash/commands/projects.ts fully before rewriting or patching it.

## Facts
- Attempted to write full content to ui-tui/src/app/slash/commands/projects.ts via hermes_tools.write_file.
- write_file refused: file exists and this task has not seen its full current content (never read / only partial view); must read the file first.
- Absolute path: /Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/projects.ts
- Second error: KeyError: 'lint' at cell line 92 — the write_file return value has no 'lint' key on refusal, so the print(...) indexing crashed (exit_code 1, 1 tool call made).
- Planned module implements SlashCommand `projects` (alias `proj`), usage '[name|slug | list | pick]'.
- Bare `/projects` or `pick` calls patchOverlayState({ projectsPicker: true }) to open interactive picker.
- `/projects list` calls RPC `projects.list` and renders via ctx.transcript.page with projectLines(projects, activeId, cwd).
- `/projects <name|slug>` resolves via findProject then moveSessionInto(ctx.gateway.gw, project, ctx.sid) with ctx.guarded feedback; guards for missing ctx.sid and ctx.ui.busy.
- Rationale in comment: it runs in the TUI (not the slash worker) because the worker is a shadow process that can list the DB but cannot move the LIVE session's workspace.
- Imports: patchOverlayState from ../../overlayStore.js; findProject, moveSessionInto, projectLines, projectPath from ../../../domain/projects.js; rpcErrorMessage from ../../../lib/rpc.js; types from ../../../types.js and ../types.js. Re-exports findProject, projectLines, projectPath.
- Note the JS template literal alt-escape `${'`'} in generated source: `lines.join('${'\\\\n'}')` needs checking — intended newline join.

## Concepts
- TUI slash commands
- write_file safety guard requiring prior read
- Projects workspace switching
- RPC projects.list
- overlay state patching
- shadow process vs live session

## Files
- `ui-tui/src/app/slash/commands/projects.ts`
- `ui-tui/src/app/overlayStore.js`
- `ui-tui/src/domain/projects.js`
- `ui-tui/src/lib/rpc.js`
- `ui-tui/src/types.js`
- `ui-tui/src/app/slash/types.js`

_Importance: 3 · Confidence: 1_
