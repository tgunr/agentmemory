---
type: FileRead
title: Read mirror-okf.sh AgentMemory-to-OKF mirror script
description: Read /Volumes/AI/agentmemory-hooks/mirror-okf.sh via read_file tool
resource: agentmemory://observation/obs_my1cjd0w_a43b706958ea
tags: ["AgentMemory export", "OKF bundle mirror", "Hermes cron", "iii file-based KV store", "HTTP export paging with 413 backoff", "ssh tunnel", "ZFS dataset /beta/ai", "fileread"]
timestamp: 2026-12-24T09:15:34.448510+00:00
source: agentmemory
session_id: local-403be1c611477896aee643b9fc15fe88751fa0147c8423fea7f95654f2270499
importance: 5
confidence: 1
---
# Summary

Read the mirror-okf.sh bash script that orchestrates nightly AgentMemory corpus export via Hermes cron on mini.local. The script uses a split architecture: local export then streaming to pve.local for ZFS-backed bundle building on /beta/ai to avoid slow SMB write performance. It supports direct iii KV store reads (now disabled since AgentMemory moved to pve behind an ssh tunnel) and an HTTP fallback export endpoint with adaptive paging on 413 responses, enforcing strict failure and success output contracts for cron delivery.

## Facts
- Script mirror-okf.sh mirrors the AgentMemory service into the OKF bundle, running nightly via Hermes cron on mini.local
- Split-run: exports corpus locally, streams merged JSON to pve.local where mirror-okf-remote.sh builds the bundle and commits it
- Bundle lives on pve's local ZFS dataset /beta/ai; mini sees pve over SMB, local build costs 162-438 ms/file vs ~0.2 ms/file on pve
- AgentMemory v0.9.33 (verified 2026-12-15); primary export reads iii file-based KV store directly at ~/data/agentmemory/data/state_store.db/mem%3A<scope>.bin (scopes: sessions, mem:obs:<sessionId>, memories, graph:nodes)
- Fallback export: GET http://127.0.0.1:3111/agentmemory/export (POST returns 405), responses frame-guarded at ~60 MiB (413), paging via ?collections=...&maxSessions/collectionLimit=N&offset/collectionOffset=M; on 413 page limit is halved and retried
- AgentMemory moved to pve (10.1.2.1:3111) behind ssh tunnel com.davec.agentmemory-tunnel; AM_STORE_DIR set to /nonexistent-agentmemory-store-moved-to-pve so direct-read path is disabled
- Failure contract: prints AUTH_FAILED / EXPORT_FAILED / BRIDGE_FAILED and exits 1; success contract: prints COMMITTED_AND_PUSHED / COMMITTED_LOCAL_ONLY / NO_CHANGES, optionally PARENT_POINTER_BUMPED
- Secret loaded from ~/.agentmemory/.env via grep '^AGENTMEMORY_SECRET=' | tail -1 | cut -d= -f2- (placeholder line may come first)
- Config: B=http://127.0.0.1:3111, PVE=davec@pve.local, REMOTE_HOOKS=/beta/ai/agentmemory-hooks, CHUNK=1000, COLL_LIMIT=10000, MAX_EXPORT_TRIES=3, EXPORT_TIMEOUT=300

## Concepts
- AgentMemory export
- OKF bundle mirror
- Hermes cron
- iii file-based KV store
- HTTP export paging with 413 backoff
- ssh tunnel
- ZFS dataset /beta/ai

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_
