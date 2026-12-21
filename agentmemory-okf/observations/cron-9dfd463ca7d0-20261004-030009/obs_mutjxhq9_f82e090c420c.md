---
type: FileRead
title: Read mirror-okf.sh bash script for AgentMemory to OKF bundle mirroring
description: Lines 1-30 of 136 (truncated); script exports local AgentMemory corpus and streams to pve.local for bundle building
resource: agentmemory://observation/obs_mutjxhq9_f82e090c420c
tags: ["bash script", "HTTP API pagination", "AgentMemory export", "OKF bundle", "cron job", "ZFS dataset", "mktemp", "split-run deployment", "fileread"]
timestamp: 2026-10-04T08:21:14.620644+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20261004_030009
importance: 5
confidence: 1
---
# Summary

Read the first 30 lines of mirror-okf.sh, a bash script that mirrors the local AgentMemory service into the OKF bundle. It runs nightly via Hermes cron on mini.local, paginates the /agentmemory/export HTTP endpoint to avoid invocation timeouts on large stores, merges pages into one export blob, and streams the result to pve.local where a remote script builds the bundle on a ZFS dataset. The script defines strict failure and success output contracts for cron delivery.

## Facts
- Script path: /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Runs nightly via Hermes cron on mini.local as a split-run: exports corpus locally, streams merged JSON to pve.local
- Remote side: mirror-okf-remote.sh on pve.local builds the bundle and commits it
- Bundle lives on pve's ZFS dataset /beta/ai; mini sees it only over SMB
- Building locally would cost 162-438 ms/file (~3-4.5 h) vs ~0.2 ms/file on pve
- /agentmemory/export serializes ENTIRE corpus over iii state channel and trips invocation timeout (500) on large stores
- Export supports ?maxSessions=N&offset=M for paging in bounded chunks
- Global scopes (memories, graph, semantic, ...) are identical on every page; taken from final chunk
- Failure contract: prints AUTH_FAILED / EXPORT_FAILED / BRIDGE_FAILED and exits 1
- Success contract: prints COMMITTED_AND_PUSHED / COMMITTED_LOCAL_ONLY / NO_CHANGES, optionally PARENT_POINTER_BUMPED
- B=http://127.0.0.1:3111; PVE default=davec@pve.local; REMOTE_HOOKS=/beta/ai/agentmemory-hooks
- macOS/BSD mktemp template must have TRAILING X's; mid-name X's return literal path causing EEXIST (killed 2026-09-18 run)
- Temp files: MERGED=/tmp/okf-export-merged-XXXXXX, PAGE=/tmp/okf-export-page-XXXXXX, cleaned via trap on EXIT
- File size: 6603 bytes, 136 total lines, output truncated at line 30

## Concepts
- bash script
- HTTP API pagination
- AgentMemory export
- OKF bundle
- cron job
- ZFS dataset
- mktemp
- split-run deployment

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_
