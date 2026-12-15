---
type: Search
title: Search main.ts for connection registry and IPC handlers
description: Locating desktop connection management logic in Electron main process
resource: agentmemory://observation/obs_mtd82fqf_2e32392b65e6
tags: ["Electron IPC", "OAuth session partitioning", "Multi-connection registry", "userData directory", "search"]
timestamp: 2026-08-28T17:25:08.772137+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 6
confidence: 1
---
# Summary

The search identified where desktop connection registries and OAuth session partitions are defined in the Electron main process. This confirms the transition to a v2 multi-connection registry system located in the user data directory.

## Facts
- DESKTOP_CONNECTIONS_REGISTRY_PATH is located in app.getPath('userData') as 'connections.json'
- The registry uses a v2 multi-connection model (named agent sources) designed to coexist with the v1 connection.json
- The registry file has the same security posture as connection.json (encrypted tokens, 0600 permissions)
- resolveOauthPartitionForUrl uses the desktop connections registry to determine cookie partitions for OAuth sessions

## Concepts
- Electron IPC
- OAuth session partitioning
- Multi-connection registry
- userData directory

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/main.ts`

_Importance: 6 · Confidence: 1_
