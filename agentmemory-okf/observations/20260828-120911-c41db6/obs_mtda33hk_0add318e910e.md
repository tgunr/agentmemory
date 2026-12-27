---
type: Search
title: Search for openGatewayAgent definition and ssh references in store
description: Investigating where openGatewayAgent is defined and how ssh connections are handled
resource: agentmemory://observation/obs_mtda33hk_0add318e910e
tags: ["gateway agent connection", "ssh remote connection", "connection store", "search"]
timestamp: 2026-08-28T18:21:38.789832+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A grep across the desktop store directory located all references to openGatewayAgent and ssh. openGatewayAgent is imported into connections.ts and exercised heavily by its test suite, including ordering assertions against ensureGatewayAgent. ssh remote connections are handled in cron impact scoping, gateway connection scoping, and managed updates, but the actual definition/export of openGatewayAgent was not found in these store files, indicating it lives in an imported module.

## Facts
- openGatewayAgent is imported in src/store/connections.ts at line 20 and invoked at line 341 as openGatewayAgent(connectionId, targetProfile)
- connections.test.ts mocks openGatewayAgent and asserts call order relative to ensureGatewayAgent (invocationCallOrder comparison at line 423)
- Several store modules handle ssh remote connections: cron-model-impact-scope.ts checks connection.remoteKind === 'ssh'
- gateway-connection-scope handles primary gateway connection ids like 'homelab-ssh' with trimming
- managed-updates references ssh connection ids such as 'linux-ssh'

## Concepts
- gateway agent connection
- ssh remote connection
- connection store

## Files
- `src/store/connections.ts`
- `src/store/connections.test.ts`
- `src/store/cron-model-impact-scope.ts`
- `src/store/gateway-connection-scope.ts`
- `src/store/managed-updates.ts`

_Importance: 4 · Confidence: 1_
