---
type: Search
title: Search TS files for connection registry references
description: Search in the desktop Electron app for connection and registry symbols
resource: agentmemory://observation/obs_mtd490ss_8645ebe890fe
tags: ["connection registry", "Electron desktop app", "TypeScript", "backend scope key", "profile override migration", "search"]
timestamp: 2026-08-28T15:38:17.546404+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

A codebase search found 40 TypeScript matches in the desktop Electron app for connection and registry symbols. The results point to connection registry lookups and tests covering roster duplicates, migrations, and invalid config fallback, which are relevant to understanding connection routing and persistence.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/apps/desktop/electron with file_glob *.ts and pattern connections|registerConnection|gatewayConnection|buildRegistry, limit 40; total_count was 40.
- window-connection-route.ts line 34 resolves a route source by looking up registry.connections for a connection whose id equals route.connectionId.
- gateway-file-download.ts line 67 contains a comment that connections must never fall through to the legacy profile pool.
- connection-registry.test.ts contains assertions about registry.connections lookups by id and kind, added local and SSH copies, reordering, duplicate handling, and a single local fallback for invalid configs.
- Tests also cover backendScopeKey for non-local connections, roster collapsing of connections with the same install_id to one row per profile, migration importing per-profile override blocks as extra connections, token shape with v set to 1, and a remote connection port of 2222.

## Concepts
- connection registry
- Electron desktop app
- TypeScript
- backend scope key
- profile override migration

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/window-connection-route.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/gateway-file-download.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/connection-registry.test.ts`

_Importance: 3 · Confidence: 1_
