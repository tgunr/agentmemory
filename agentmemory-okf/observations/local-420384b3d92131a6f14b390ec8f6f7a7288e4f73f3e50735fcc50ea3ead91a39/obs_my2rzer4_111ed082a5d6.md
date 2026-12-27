---
type: FileRead
title: Read mirror-okf.sh AgentMemory mirroring script
description: /Volumes/AI/agentmemory-hooks/mirror-okf.sh
resource: agentmemory://observation/obs_my2rzer4_111ed082a5d6
tags: ["AgentMemory mirroring", "OKF bundle", "Hermes cron", "HTTP export paging", "shell script", "fileread"]
timestamp: 2026-12-25T09:15:43.600002+00:00
source: agentmemory
session_id: local-420384b3d92131a6f14b390ec8f6f7a7288e4f73f3e50735fcc50ea3ead91a39
importance: 5
confidence: 1
---
# Summary

Read the mirror-okf.sh bash script which exports AgentMemory corpus nightly via Hermes cron on mini.local and streams merged JSON to pve.local for bundle building. The script supports direct KV-store reads (now disabled since AgentMemory moved to pve) and HTTP fallback paging with adaptive halving on 413 responses. Defines failure and success output contracts for cron delivery.

## Facts
- Script path: /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Runs nightly via Hermes cron on mini.local as task cron:9dfd463ca7d0:3e77c188115248fe991b5400580fdbf6
- Mirrors AgentMemory service (v0.9.33) into OKF bundle on pve.local
- AgentMemory moved to pve (10.1.2.1:3111) behind ssh tunnel com.davec.agentmemory-tunnel; direct-read path disabled
- Fallback export via GET http://127.0.0.1:3111/agentmemory/export with paging; POST returns 405; 413 triggers halved page limit retry
- Failure contract: prints AUTH_FAILED / EXPORT_FAILED / BRIDGE_FAILED and exits 1
- Success contract: prints COMMITTED_AND_PUSHED / COMMITTED_LOCAL_ONLY / NO_CHANGES, optionally PARENT_POINTER_BUMPED
- Bundle built remotely by mirror-okf-remote.sh on pve ZFS dataset /beta/ai
- Secret loaded from ~/.agentmemory/.env using grep '^AGENTMEMORY_SECRET=' | tail -1 | cut -d= -f2-

## Concepts
- AgentMemory mirroring
- OKF bundle
- Hermes cron
- HTTP export paging
- shell script

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_
