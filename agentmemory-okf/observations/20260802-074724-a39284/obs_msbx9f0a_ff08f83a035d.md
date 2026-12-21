---
type: file_edit
title: Add session store mocking to resolve-stored-session test
description: resolve-stored-session.test.ts
resource: agentmemory://observation/obs_msbx9f0a_ff08f83a035d
tags: ["Vitest vi.mock", "TypeScript error [2552]", "dead-id eviction", "localStorage mocking", "file_edit"]
timestamp: 2026-08-02T14:55:10.128798+00:00
source: agentmemory
session_id: 20260802_074724_a39284
importance: 4
confidence: 1
---
# Summary

The test file was patched to mock @/store/session so dead-session-id eviction can be asserted without touching Electron localStorage. The edit added the vi.mock block and two mock variables, but introduced TypeScript errors because getRememberedSessionId/setRememberedSessionId are not in scope outside the vi.mock factory, so the fix is incomplete until those names are imported or referenced correctly.

## Facts
- Modified /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts via patch mode replace
- Added vi.mock('@/store/session') mocking getRememberedSessionId and setRememberedSessionId while keeping the rest of the module real via importActual
- Added mockGetRememberedSessionId and mockSetRememberedSessionId variables for dead-id eviction assertions without Electron localStorage
- Patch succeeded but LSP introduced TS errors [2552]: Cannot find name 'getRememberedSessionId' at line 25 and 'setRememberedSessionId' at line 26
- Lint skipped; LSP handles .ts files

## Concepts
- Vitest vi.mock
- TypeScript error [2552]
- dead-id eviction
- localStorage mocking

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts`

_Importance: 4 · Confidence: 1_
