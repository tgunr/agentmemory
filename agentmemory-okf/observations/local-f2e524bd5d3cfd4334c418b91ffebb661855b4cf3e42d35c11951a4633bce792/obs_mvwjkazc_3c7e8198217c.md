---
type: Search
title: Search slash command registry and dispatch logic
description: Investigating how slash commands are identified and executed in ui-tui
resource: agentmemory://observation/obs_mvwjkazc_3c7e8198217c
tags: ["slash commands", "command dispatch", "command registry", "error handling fallback", "search"]
timestamp: 2026-10-31T15:14:00.213608+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 5
confidence: 1
---
# Summary

The search identified the registry implementation for slash commands and how they are looked up. It also revealed the relationship between slash.exec and command.dispatch, showing that command.dispatch is a fallback used when certain error codes (like 4018) are encountered.

## Facts
- findSlashCommand is imported from './slash/registry.js' into useSubmission.ts and createSlashHandler.ts
- findSlashCommand implementation uses a byName.get() map in src/app/slash/registry.ts
- Tests indicate command.dispatch is used as a fallback mechanism, particularly for skill commands or when handling 4018 "not mine" refusal errors
- slash.exec appears to be the primary execution mechanism, with command.dispatch serving as a secondary or fallback route

## Concepts
- slash commands
- command dispatch
- command registry
- error handling fallback

## Files
- `src/app/useSubmission.ts`
- `src/app/slash/registry.ts`
- `src/app/createSlashHandler.ts`
- `src/__tests__/createSlashHandler.test.ts`

_Importance: 5 · Confidence: 1_
