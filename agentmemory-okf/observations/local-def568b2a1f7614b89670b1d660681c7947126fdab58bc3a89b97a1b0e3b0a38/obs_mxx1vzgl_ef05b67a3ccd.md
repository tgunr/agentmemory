---
type: FileRead
title: Read mirror-okf.sh AgentMemory export script
description: Nightly cron job mirroring AgentMemory service to OKF bundle on pve.local
resource: agentmemory://observation/obs_mxx1vzgl_ef05b67a3ccd
tags: ["AgentMemory export", "cron job", "OKF bundle mirroring", "HTTP paging with 413 retry", "KV store direct read", "fileread"]
timestamp: 2026-12-21T09:06:22.917300+00:00
source: agentmemory
session_id: local-def568b2a1f7614b89670b1d660681c7947126fdab58bc3a89b97a1b0e3b0a38
importance: 5
confidence: 1
---
# Summary

Read the mirror-okf.sh bash script which orchestrates nightly AgentMemory corpus exports via Hermes cron. The script uses a split-run architecture: local export then streaming to pve.local where a remote hook builds the OKF bundle and commits it. It details both direct KV store and HTTP fallback export paths with specific failure/success output contracts for cron delivery.

## Facts
- File path: /beta/ai/agentmemory-hooks/mirror-okf.sh
- Script runs nightly via Hermes cron on mini.local, split-run producing corpus export then streaming merged JSON to pve.local
- AgentMemory v0.9.33; primary export path is direct file-based KV store read (~7s), fallback is HTTP GET /agentmemory/export with paging
- Fallback paging: sessions+observations use ?collections=sessions&maxSessions=N&offset=M; memories/graphNodes use ?collections=<name>&collectionLimit=N&collectionOffset=M
- On HTTP 413, page limit is halved and retried at same offset; ~12-80s per call due to collectAll() on every call
- Failure contract: prints AUTH_FAILED / EXPORT_FAILED / BRIDGE_FAILED and exits 1
- Success contract: prints COMMITTED_AND_PUSHED / COMMITTED_LOCAL_ONLY / NO_CHANGES, optionally PARENT_POINTER_BUMPED
- AgentMemory store moved to pve (10.1.2.1:3111) behind ssh tunnel com.davec.agentmemory-tunnel; direct-read path disabled
- Secret loaded from ~/.agentmemory/.env using tail -1 to skip placeholder line first

## Concepts
- AgentMemory export
- cron job
- OKF bundle mirroring
- HTTP paging with 413 retry
- KV store direct read

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_
