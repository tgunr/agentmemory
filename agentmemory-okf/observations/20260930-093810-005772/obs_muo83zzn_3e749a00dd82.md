---
type: FileRead
title: Read session-context store test file
description: Read lines 1-70 of 205 from /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-context.test.ts
resource: agentmemory://observation/obs_muo83zzn_3e749a00dd82
tags: ["Vitest", "store state management", "mocking", "fileread"]
timestamp: 2026-09-30T14:51:31.953533+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 4
confidence: 1
---
# Summary

Read the beginning of a Vitest test file for the session-context store. The test mocks project navigation, resets global store state before each test, and begins verifying safe degradation when no session data has been published. The file was truncated at line 70 of 205.

## Facts
- File is a Vitest test suite for $sessionContext store at apps/desktop/src/store/session-context.test.ts
- Imports mocks @/store/projects goToProject as vi.fn and resets store state (connection, gatewayState, connectionsRegistry, profiles, projectScope, projectId, projectTree, RPC availability) in beforeEach
- First test case "degrades safely when nothing has published yet" asserts gateway defaults to connectionId null
- File is 205 lines total, 6170 bytes, only first 70 lines returned (truncated)

## Concepts
- Vitest
- store state management
- mocking

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-context.test.ts`

_Importance: 4 · Confidence: 1_
