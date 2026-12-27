---
type: CommandRun
title: Found slash command dispatch files in desktop app
description: Search for slash.exec and command.dispatch in use-prompt-actions
resource: agentmemory://observation/obs_mt4ij1y7_62e8a4d722cb
tags: ["slash commands", "command dispatch", "desktop app", "commandrun"]
timestamp: 2026-08-22T15:08:04.635855+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

The terminal command searched for slash command dispatch logic in the desktop app. While the initial grep in use-prompt-actions/index.ts found no matches, a broader file search revealed the slash command infrastructure is split across several files. The primary dispatch hook is at apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts, with command definitions in apps/desktop/src/lib/desktop-slash-commands.ts and references in apps/desktop/src/store/goals.ts.

## Facts
- grep for slash.exec|command.dispatch|catalog in apps/desktop/src/app/session/hooks/use-prompt-actions/index.ts returned no matches
- Found 8 files with "slash" in path under apps/desktop/src
- Files containing "slash.exec": apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts, apps/desktop/src/lib/desktop-slash-commands.ts, apps/desktop/src/store/goals.ts
- Primary slash command dispatch hook located at apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts
- Command catalog/lib at apps/desktop/src/lib/desktop-slash-commands.ts

## Concepts
- slash commands
- command dispatch
- desktop app

## Files
- `apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts`
- `apps/desktop/src/lib/desktop-slash-commands.ts`
- `apps/desktop/src/store/goals.ts`
- `apps/desktop/src/app/chat/composer/slash-refs.ts`
- `apps/desktop/src/app/chat/composer/hooks/use-slash-completions.ts`

_Importance: 4 · Confidence: 1_
