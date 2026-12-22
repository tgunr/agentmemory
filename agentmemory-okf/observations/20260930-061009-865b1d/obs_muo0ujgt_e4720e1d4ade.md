---
type: CommandRun
title: Inspected gateway-switch test and vitest projects config
description: Hermes desktop app store test and vitest workspace configuration
resource: agentmemory://observation/obs_muo0ujgt_e4720e1d4ade
tags: ["vitest projects", "unit testing", "store mocking", "gateway switch", "commandrun"]
timestamp: 2026-09-30T11:28:13.323062+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

The command inspected the head of gateway-switch.test.ts and the vitest projects configuration. It revealed the test's dependencies across multiple stores, its mocked modules, and that vitest is configured with two projects: reactUi and electronNative.

## Facts
- Ran sed on src/store/gateway-switch.test.ts (lines 1-60) and grep for "projects" in vitest config files
- Test file imports from stores: layout, project-scope, session, session-states, todos, transcript-tail
- Test imports gateway-switch functions: $gatewaySwitching, beginGatewaySwitch, endGatewaySwitch, recoverActiveSourceAfterFailedGatewaySwitch, registerGatewaySwitchLifecycle, wipeSessionListsForGatewaySwitch
- vi.mock used for @/lib/query-client (invalidateProfileScopedQueries) and @/store/profile (invalidateProfileListFetches)
- Describe block is named 'wipeSessionListsForGatewaySwitch'
- vitest.config.ts line 38: projects: [reactUi, electronNative]

## Concepts
- vitest projects
- unit testing
- store mocking
- gateway switch

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/gateway-switch.test.ts`
- `~/.hermes/hermes-agent/apps/desktop/vitest.config.ts`

_Importance: 5 · Confidence: 1_
