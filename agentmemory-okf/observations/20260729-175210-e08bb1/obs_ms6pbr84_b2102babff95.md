---
type: CommandRun
title: Build detected missing exports in desktop app
description: npm run build output filtered for missing export errors
resource: agentmemory://observation/obs_ms6pbr84_b2102babff95
tags: ["TypeScript missing exports", "desktop app build", "commandrun"]
timestamp: 2026-07-29T23:14:11.469682+00:00
source: agentmemory
session_id: 20260729_175210_e08bb1
importance: 5
confidence: 1
---
# Summary

A post-build check on the desktop application identified four symbols that are referenced but not exported from their source modules. The build output was filtered for missing export patterns, revealing unresolved references in slash commands, session store, and inline refs modules. These missing exports must be added to resolve the build errors.

## Facts
- Working directory: ~/.hermes/hermes-agent/apps/desktop
- Command: npm run build piped through grep for "Missing export|not exported"
- "desktopSlashCommandArgumentMode" is not exported by src/lib/desktop-slash-commands.ts
- "rankSkillCommands" is not exported by src/lib/desktop-slash-commands.ts
- "touchSessionActivity" is not exported by src/store/session.ts
- "writeSessionDrag" is not exported by src/app/chat/composer/inline-refs.ts
- Exit code 0; grep matched 4 missing export lines

## Concepts
- TypeScript missing exports
- desktop app build

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/session.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/inline-refs.ts`

_Importance: 5 · Confidence: 1_
