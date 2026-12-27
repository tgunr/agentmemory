---
type: FileRead
title: Read session-context.test.ts lines 76-105
description: Test verifying gateway, profile, and project exposed together
resource: agentmemory://observation/obs_muo8crhb_59624d971be8
tags: ["session context", "store testing", "gateway profile", "project scope", "fileread"]
timestamp: 2026-09-30T14:58:20.828920+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 2
confidence: 1
---
# Summary

Read a slice of the session-context test file covering the "exposes gateway, profile, and project together" test case. It sets up connection, gateway, profile, and project state stores to verify they are combined in session context.

## Facts
- File has 205 total lines; read returned 76-105 (truncated)
- Test sets connection to remote mode with baseUrl http://localhost:8642 and connectionId conn_ssh
- Test sets gatewayState to 'open', connectionsRegistry to registryFixture, activeGatewayProfile to 'work'
- Test sets projectScope and activeProjectId to 'p_abc123' with projectTree containing hermes-agent and spotlights
- Earlier lines 76-82 assert project context defaults: scopeId 'all', activeId null, label null, loading false, available true, options []

## Concepts
- session context
- store testing
- gateway profile
- project scope

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-context.test.ts`

_Importance: 2 · Confidence: 1_
