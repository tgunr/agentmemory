---
type: FileRead
title: Read gateway-switch test file header
description: Displayed lines 1-60 of src/store/gateway-switch.test.ts via sed
resource: agentmemory://observation/obs_muo2pjb9_5d2f07b05748
tags: ["vitest unit testing", "state management store tests", "fileread"]
timestamp: 2026-09-30T12:20:19.073632+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

The agent read the first 60 lines of the gateway-switch test file to inspect its imports, mocks, and the start of the test suite. This establishes context for understanding how the gateway-switch store module is tested, including its dependencies on layout, session, transcript-tail, and profile stores.

## Facts
- File path: ~/.hermes/hermes-agent/apps/desktop/src/store/gateway-switch.test.ts
- Test framework: vitest (imports afterEach, beforeEach, describe, expect, it, vi)
- Imports from '@/store/layout', '@/store/project-scope', '@/store/session', '@/store/session-states', '@/store/todos', '@/store/transcript-tail'
- Imports gateway-switch module under test: $gatewaySwitching, beginGatewaySwitch, endGatewaySwitch, recoverActiveSourceAfterFailedGatewaySwitch, registerGatewaySwitchLifecycle, wipeSessionListsForGatewaySwitch
- Mocks '@/lib/query-client' with invalidateProfileScopedQueries vi.fn()
- Mocks '@/store/profile' with invalidateProfileListFetches vi.fn()
- First describe block tests 'wipeSessionListsForGatewaySwitch'; beforeEach sets $gatewaySwitching.set(false)
- Exit code 0, no error

## Concepts
- vitest unit testing
- state management store tests

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/gateway-switch.test.ts`

_Importance: 3 · Confidence: 1_
