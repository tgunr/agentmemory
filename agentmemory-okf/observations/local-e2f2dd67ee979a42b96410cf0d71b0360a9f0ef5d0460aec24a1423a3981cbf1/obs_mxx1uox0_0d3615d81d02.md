---
type: FileRead
title: Read mirror-okf.sh AgentMemory export script
description: post_tool_call hook output for read_file on mirror-okf.sh
resource: agentmemory://observation/obs_mxx1uox0_0d3615d81d02
tags: ["shell script", "cron job", "AgentMemory", "KV store", "HTTP export paging", "ssh tunnel", "mirror-okf.sh", "OKF bundle", "fileread"]
timestamp: 2026-12-21T09:05:22.596508+00:00
source: agentmemory
session_id: local-e2f2dd67ee979a42b96410cf0d71b0360a9f0ef5d0460aec24a1423a3981cbf1
importance: 5
confidence: 1
---
# Summary

The post_tool_call hook returned the contents of mirror-okf.sh, a bash script that exports AgentMemory corpus data either by direct KV store read or HTTP paging fallback, then streams merged JSON to pve.local for bundle building. The script was updated after AgentMemory moved to pve.local behind an SSH tunnel on 2026-12-20, disabling the local direct-read path. It includes robust secret loading, mktemp trailing-X workaround, and a defined failure/success contract for cron delivery.

## Facts
- File path: /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Script mirrors local AgentMemory service into OKF bundle, runs nightly via Hermes cron on mini.local
- AgentMemory version: v0.9.33, verified 2026-12-15
- Primary export: direct read of iii file-based KV store at ~/data/agentmemory/data/state_store.db/mem%3A<scope>.bin, scopes: sessions, mem:obs:<sessionId>, memories, graph:nodes
- Fallback export: GET /agentmemory/export (POST returns 405), inline responses frame-guarded at ~60 MiB (413), paging supported with adaptive halving on 413
- AgentMemory moved to pve.local (10.1.2.1:3111) behind ssh tunnel com.davec.agentmemory-tunnel on 2026-12-20; direct-read path disabled (AM_STORE_DIR set to /nonexistent-agentmemory-store-moved-to-pve)
- Exported JSON streamed to pve.local where mirror-okf-remote.sh builds the bundle and commits it to ZFS dataset /beta/ai
- Failure contract: prints AUTH_FAILED / EXPORT_FAILED / BRIDGE_FAILED and exits 1
- Success contract: prints COMMITTED_AND_PUSHED / COMMITTED_LOCAL_ONLY / NO_CHANGES, optionally PARENT_POINTER_BUMPED
- Secret loaded from ~/.agentmemory/.env via grep AGENTMEMORY_SECRET= | tail -1 | cut -d= -f2- to handle placeholder-first-line gotcha
- Temp files use mktemp with trailing X's (/tmp/okf-export-merged-XXXXXX, /tmp/okf-export-page-XXXXXX) to avoid BSD mktemp mid-name literal path bug

## Concepts
- shell script
- cron job
- AgentMemory
- KV store
- HTTP export paging
- ssh tunnel
- mirror-okf.sh
- OKF bundle

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_
