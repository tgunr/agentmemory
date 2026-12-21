---
type: CommandRun
title: Vitest identifies failing tests in ui-tui
description: Ran npx vitest run on src/__tests__ and parsed failure output
resource: agentmemory://observation/obs_mvwj2hjj_f7c6528a56e2
tags: ["vitest", "test failure analysis", "TypeScript testing", "commandrun"]
timestamp: 2026-10-31T15:00:08.904931+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 5
confidence: 1
---
# Summary

Executed vitest on the ui-tui test suite and parsed the output to extract unique failing test identifiers. The command surfaced multiple failing test files under src/__tests__, with specific line numbers pointing to assertion failures, particularly across createGatewayEventHandler-related tests and several integration tests. This provides a focused list of test failures needing investigation.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/ui-tui
- Command filtered vitest output for FAIL/❯ lines, extracted second column, sorted unique, limited to 30 results
- Exit code 0, no error
- Failing test files include billingStepUp.test.tsx, busyQueueAdmission.test.tsx (line 104:13), canonicalStartupImage.test.ts (line 31:23), clarifyBatchReconnect.test.tsx (line 109:18)
- Failing test files include coldPendingRenderer.test.tsx and multiple createGatewayEventHandler variants: deferredPick (27:5), notice (75:23), main (100:21), usage (52:21), usageLimit (79:5), wake (26:3)
- Failing test files include gatewayBrowserLinks.test.ts (line 51:5)
- Extracted identifiers also include function names: Module.createGatewayEventHandler, coldResume, colorizeEcho, colorizeHint, createGatewayEventHandler, fgSeq, hintCursorCell, mount

## Concepts
- vitest
- test failure analysis
- TypeScript testing

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/__tests__/billingStepUp.test.tsx`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/__tests__/busyQueueAdmission.test.tsx`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/__tests__/createGatewayEventHandler.test.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/__tests__/gatewayBrowserLinks.test.ts`

_Importance: 5 · Confidence: 1_
