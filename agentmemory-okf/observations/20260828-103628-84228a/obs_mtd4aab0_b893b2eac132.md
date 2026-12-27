---
type: FileRead
title: Read connection registry normalization and v1 migration logic
description: Lines 1180-1294 of connection-registry.ts
resource: agentmemory://observation/obs_mtd4aab0_b893b2eac132
tags: ["connection registry migration", "v1 to v2 registry migration", "connection deduplication", "SSH config normalization", "migración de registro de conexiones", "fileread"]
timestamp: 2026-08-28T15:39:16.522186+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

Read the tail end of a connection registry normalization routine and the beginning of the v1-to-v2 migration function. The code shows how legacy connection.json entries are transformed into the v2 ConnectionRegistry shape, with deduplication by URL/SSH fingerprint, label derivation, and fallback to a local connection. This matters for understanding how existing user connections are preserved during upgrades.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/electron/connection-registry.ts
- Normalization function ensures at least one local connection exists, defaulting primary and lastUsed to LOCAL_CONNECTION_ID if stored references are missing
- Normalized ConnectionRegistry output includes version, primary, launchMode, lastUsed, connections, and optional quarantined array
- migrateV1ToRegistry imports v1 connection.json shape (global mode + remote block + per-profile profiles map) into v2 registry
- v1 migration derives labels (URL host, SSH host, "This device") and uniques them by suffixing; active v1 global connection becomes primary
- addRemoteLike dedups cloud/remote entries by fingerprint `${kind}:${url}` and supports token, headers, and org fields
- addSsh normalizes SSH config and dedups by `ssh:${user}@${host}:${port}` fingerprint

## Concepts
- connection registry migration
- v1 to v2 registry migration
- connection deduplication
- SSH config normalization
- migración de registro de conexiones

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/connection-registry.ts`

_Importance: 5 · Confidence: 1_
