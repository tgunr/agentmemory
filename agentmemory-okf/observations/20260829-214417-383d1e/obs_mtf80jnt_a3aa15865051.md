---
type: Search
title: Search for SSH session token, backend lock, and spawn patterns in desktop app
description: Broad grep across *.ts files in apps/desktop for remote lifecycle and singleton patterns
resource: agentmemory://observation/obs_mtf80jnt_a3aa15865051
tags: ["SSH remote lifecycle", "backend lock file", "session token file", "spawn command construction", "singleton management", "search"]
timestamp: 2026-08-30T02:59:12.902194+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 4
confidence: 1
---
# Summary

A broad search across the desktop app's TypeScript files surfaced the remote backend lifecycle and SSH session token machinery, concentrated in remote-lifecycle.test.ts, plus scattered singleton and "already running" references. The matches confirm the SSH ownership/lock-file flow and spawn command construction are tested end-to-end, with failure paths for outdated remotes.

## Facts
- Search pattern matched 50 results across multiple files under apps/desktop
- remote-lifecycle.test.ts contains extensive references to ssh-session-token-file and backend.lock.json paths
- lockfilePath(OWNERSHIP_ID) resolves to ~/.hermes/desktop-ssh/{OWNERSHIP_ID}/backend.lock.json
- buildSpawnCommand includes --ssh-session-token-file when tokenFilePath is provided
- spawnRemoteDashboard fails with update-required when remote lacks --ssh-session-token-file support
- Singleton references appear in gateway.ts, composer-popout.ts, dnd-manager.ts, and runtime-loader.ts
- update-marker.ts reports "An update is already running" with PID and elapsed time
- types.ts and use-message-stream reference "already running elsewhere" for session attachment

## Concepts
- SSH remote lifecycle
- backend lock file
- session token file
- spawn command construction
- singleton management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/remote-lifecycle.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/update-marker.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/gateway.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/types.ts`

_Importance: 4 · Confidence: 1_
