---
type: Search
title: Searched connection registry for connections.json and userData paths
description: Search of connection-registry.ts in the Electron desktop app directory
resource: agentmemory://observation/obs_mtd49wrp_a7047d3abe62
tags: ["connection registry", "Electron desktop app", "connections.json persistence", "userData path resolution", "migrateV1ToRegistry", "primary identity publication", "recovery behavior", "search"]
timestamp: 2026-08-28T15:38:58.978067+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

A file search was run in the Electron desktop app directory to locate connection registry persistence logic. It returned four comment references in connection-registry.ts covering connections.json recovery, primary identity publication, one-time V1 migration, and manual recovery. These references help identify important behavior around connection registry storage without needing a full file read.

## Facts
- Search targeted connection-registry.ts for connections.json, REGISTRY_FILE, userData path joins, getPath('userData'), and registryPath, with a limit of 25.
- Found 4 matches, all in /Users/davec/.hermes/hermes-agent/apps/desktop/electron/connection-registry.ts.
- Line 80 comment says recovery requires deleting connections.json and never loses the user's data.
- Line 1413 comment says Apply must publish the same primary identity to connections.json.
- Line 1487 comment says migrateV1ToRegistry runs exactly once, only when connections.json does not exist.
- Line 1493 comment says manually editing connections.json by hand is the only recovery today.

## Concepts
- connection registry
- Electron desktop app
- connections.json persistence
- userData path resolution
- migrateV1ToRegistry
- primary identity publication
- recovery behavior

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/connection-registry.ts`

_Importance: 3 · Confidence: 1_
