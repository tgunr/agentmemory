---
type: Search
title: Found connection registry and session connection files across desktop app
description: Searched for connection-registry/connections.list/loadConnections/listConnections patterns in /Users/davec/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mtd496s1_8f3d446b22ab
tags: ["connection registry", "session connection management", "desktop app architecture", "search"]
timestamp: 2026-08-28T15:38:25.295628+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

A file search across the desktop app codebase identified 16 files related to connection registry and session connection management. The results span src/ (API, store, lib) and electron/ directories, revealing both production implementation files and their corresponding tests. This establishes the scope of the connection management subsystem for any future refactoring or feature work.

## Facts
- Search returned 16 total files matching the pattern connection-registry|connections.list|loadConnections|listConnections
- Key implementation files include electron/connection-registry.ts, src/store/connections.ts, src/api/sessions.ts, and src/store/session-owner-resolution.ts
- Test files found: connection-registry.test.ts, backend-dial-claim.test.ts, session-request-router.test.ts, desktop-remote-route.test.ts, session-rpc-dispatcher.test.ts
- Legacy backfill file identified: src/lib/legacy-session-owner-backfill.ts
- Route identity and remote lifecycle files present: connection-route-identity.ts, remote-lifecycle.ts

## Concepts
- connection registry
- session connection management
- desktop app architecture

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/connection-registry.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/api/sessions.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-owner-resolution.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/connection-registry.test.ts`

_Importance: 3 · Confidence: 1_
