---
type: Search
title: grep for prompt.submit references in Hermes TUI codebase
description: Searched ~/.hermes/hermes-agent/ui-tui/src for prompt.submit usage
resource: agentmemory://observation/obs_mufcrd7t_8ba275a3dfdd
tags: ["prompt.submit RPC", "TypeScript code search", "Hermes TUI", "search"]
timestamp: 2026-09-24T09:51:45.062810+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

Searched the Hermes agent TUI source tree for all prompt.submit references. Found it used as an RPC method in submissionCore.ts to submit prompt text to the backend via a single stdio pipe, with defensive comments about mid-turn sends and corresponding test assertions across three test files.

## Facts
- prompt.submit appears in ui-tui/src/app/submissionCore.ts at lines 28, 83, and 93 as an RPC request
- Line 83 calls .request<PromptSubmitResponse>('prompt.submit', { session_id: liveSid, text: submitText })
- useConfigSync.ts line 335 references prompt.submit delay on the single stdio RPC pipe
- Test coverage exists in submissionCore.test.ts, createGatewayEventHandler.test.ts, and userMessages.test.ts
- Tests verify prompt.submit is issued after detect_drop resolves and that literal text reaches it verbatim

## Concepts
- prompt.submit RPC
- TypeScript code search
- Hermes TUI

## Files
- `ui-tui/src/app/submissionCore.ts`
- `ui-tui/src/app/useConfigSync.ts`
- `ui-tui/src/__tests__/submissionCore.test.ts`
- `ui-tui/src/__tests__/createGatewayEventHandler.test.ts`
- `ui-tui/src/__tests__/userMessages.test.ts`

_Importance: 3 · Confidence: 1_
