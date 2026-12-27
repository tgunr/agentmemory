---
type: FileRead
title: Read gateway-switch.test.ts
description: Tests for wipeSessionListsForGatewaySwitch state reset logic
resource: agentmemory://observation/obs_muo1q3ae_9d00059b0fff
tags: ["gateway switch", "session state reset", "Vitest", "fileread"]
timestamp: 2026-09-30T11:52:45.338673+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

Read the test file covering gateway-switch store logic. It validates that switching gateways wipes session lists, resets loading state, clears draft workspace (cwd/branch), and handles project scope and retained todos. Output was truncated mid-test.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/gateway-switch.test.ts
- Tests wipeSessionListsForGatewaySwitch, beginGatewaySwitch, endGatewaySwitch, recoverActiveSourceAfterFailedGatewaySwitch, registerGatewaySwitchLifecycle
- First test verifies lists cleared, loading armed, retained todos removed, sessions limit reset to page size, freshDraftReady set true
- Second test verifies currentCwd and currentBranch cleared on switch (#114306)
- Third test (truncated) concerns project scope handling (#54990)
- Mocks query-client and profile store modules

## Concepts
- gateway switch
- session state reset
- Vitest

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/gateway-switch.test.ts`

_Importance: 4 · Confidence: 1_
