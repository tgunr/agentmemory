---
type: FileRead
title: Read mirror-okf.sh AgentMemory-to-OKF mirror script
description: /beta/ai/agentmemory-hooks/mirror-okf.sh
resource: agentmemory://observation/obs_mxyhbvbi_b37f422145dd
tags: ["shell script", "cron job", "AgentMemory export", "HTTP pagination", "SSH tunnel", "OKF bundle", "ZFS", "mirror-okf.sh", "fileread"]
timestamp: 2026-12-22T09:06:24.462786+00:00
source: agentmemory
session_id: local-e60408f13282da2669a03d6190cef043dae2dcec42f22fe908dd731a95e39b36
importance: 5
confidence: 1
---
# Summary

Read the mirror-okf.sh shell script, which exports AgentMemory v0.9.33 corpus nightly via cron and streams merged JSON to pve.local for bundle building and git commit. The direct file-based KV store read is disabled because AgentMemory moved to pve behind an SSH tunnel; the script now uses HTTP paging with adaptive halving on 413 responses. Defines explicit failure and success output contracts for cron delivery.

## Facts
- File path: /beta/ai/agentmemory-hooks/mirror-okf.sh
- Bash script that mirrors local AgentMemory service into the OKF bundle nightly via Hermes cron on mini.local
- AgentMemory v0.9.33, verified 2026-12-15; direct KV store read path disabled (store moved to pve.local at 10.1.2.1:3111 behind SSH tunnel com.davec.agentmemory-tunnel)
- HTTP fallback: GET http://127.0.0.1:3111/agentmemory/export (POST returns 405), inline responses frame-guarded at ~60 MiB (413)
- Paging: sessions+observations use ?collections=sessions&maxSessions=N&offset=M; memories/graphNodes use ?collections=<name>&collectionLimit=N&collectionOffset=M; on 413 page limit halved and retried at same offset
- Failure contract prints AUTH_FAILED / EXPORT_FAILED / BRIDGE_FAILED and exits 1; success contract prints COMMITTED_AND_PUSHED / COMMITTED_LOCAL_ONLY / NO_CHANGES optionally followed by PARENT_POINTER_BUMPED
- Secret loaded from ~/.agentmemory/.env via grep '^AGENTMEMORY_SECRET=' | tail -1 | cut -d= -f2- (real secret is second line, placeholder first)
- mktemp template X's must be trailing for macOS/BSD compatibility (mid-name X's return literal path causing EEXIST)
- Remote side mirror-okf-remote.sh on pve.local builds bundle and commits to local ZFS dataset /beta/ai; mini sees pve only over SMB

## Concepts
- shell script
- cron job
- AgentMemory export
- HTTP pagination
- SSH tunnel
- OKF bundle
- ZFS
- mirror-okf.sh

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_
