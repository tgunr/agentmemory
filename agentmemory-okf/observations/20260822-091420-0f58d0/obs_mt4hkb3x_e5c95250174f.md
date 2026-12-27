---
type: Search
title: Searched for command.dispatch, slash.exec, optimize, classify patterns
description: search_files across ui-tui TypeScript codebase found 40 matches
resource: agentmemory://observation/obs_mt4hkb3x_e5c95250174f
tags: ["slash.exec RPC routing", "command.dispatch RPC routing", "command classification", "patch optimization", "search"]
timestamp: 2026-08-22T14:41:03.547014+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 5
confidence: 1
---
# Summary

A search_files call scanned the ui-tui TypeScript codebase for routing and optimization patterns. It revealed that slash commands route through slash.exec RPC while skill commands fall through to command.dispatch, with tests validating both paths. The hermes-ink package contains optimize/optimizedPatches metrics related to patch merge/dedupe performance.

## Facts
- Search pattern: command.dispatch|slash.exec|optimize|classify
- Total matches: 40 across multiple .ts files
- slash.exec appears in ops.ts (3x), session.ts, createSlashHandler.ts, and tests
- command.dispatch appears in createSlashHandler.ts line 171 and test file
- optimize/optimizedPatches found in hermes-ink.d.ts and ink/frame.ts
- classifyRoute function defined in slashParity.test.ts line 76
- createSlashHandler.ts line 103 references error message for invalid command.dispatch response

## Concepts
- slash.exec RPC routing
- command.dispatch RPC routing
- command classification
- patch optimization

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/session.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/ops.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/__tests__/createSlashHandler.test.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/__tests__/slashParity.test.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/packages/hermes-ink/src/ink/frame.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/packages/hermes-ink/src/ink/optimizer.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/types/hermes-ink.d.ts`

_Importance: 5 · Confidence: 1_
