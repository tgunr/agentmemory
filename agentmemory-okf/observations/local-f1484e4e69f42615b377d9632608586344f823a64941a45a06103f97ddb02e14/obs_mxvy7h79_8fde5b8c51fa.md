---
type: FileRead
title: Read mirror-okf.sh AgentMemory mirroring script
description: /Volumes/AI/agentmemory-hooks/mirror-okf.sh
resource: agentmemory://observation/obs_mxvy7h79_8fde5b8c51fa
tags: ["AgentMemory", "OKF bundle", "shell script", "Hermes cron", "key-value store", "HTTP export API", "fileread"]
timestamp: 2026-12-20T14:35:34.485190+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

The read_file tool returned the full contents of mirror-okf.sh, a bash script that exports the AgentMemory corpus nightly and streams it to pve.local for bundle building. It supports direct KV store reads and an HTTP fallback with pagination, and defines strict failure/success contracts so cron delivers messages instead of failing silently.

## Facts
- Script mirrors the local AgentMemory service into the OKF bundle, runs nightly via Hermes cron on mini.local
- Exports corpus via direct file-based KV store read at ~/data/agentmemory/data/state_store.db or HTTP fallback GET /agentmemory/export (POST returns 405)
- AgentMemory v0.9.33, verified 2026-12-15; object-for-object identical to HTTP export page
- Streams merged JSON to pve.local where mirror-okf-remote.sh builds the bundle on ZFS dataset /beta/ai
- Failure contract: prints AUTH_FAILED / EXPORT_FAILED / BRIDGE_FAILED and exits 1
- Success contract: prints COMMITTED_AND_PUSHED / COMMITTED_LOCAL_ONLY / NO_CHANGES, optionally PARENT_POINTER_BUMPED
- Secret loaded from ~/.agentmemory/.env using tail -1 of AGENTMEMORY_SECRET line
- HTTP fallback paginates with adaptive halving on HTTP 413; CHUNK=1000, COLL_LIMIT=10000, MAX_EXPORT_TRIES=3

## Concepts
- AgentMemory
- OKF bundle
- shell script
- Hermes cron
- key-value store
- HTTP export API

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 4 · Confidence: 1_
