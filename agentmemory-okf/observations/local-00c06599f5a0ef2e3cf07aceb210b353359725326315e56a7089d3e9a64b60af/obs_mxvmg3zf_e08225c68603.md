---
type: FileRead
title: Read mirror-okf.sh AgentMemory-to-OKF export script
description: Nightly cron script on mini.local that streams AgentMemory corpus to pve.local for OKF bundle build
resource: agentmemory://observation/obs_mxvmg3zf_e08225c68603
tags: ["AgentMemory", "OKF bundle", "Hermes cron", "file-based KV store", "JSONDecoder.raw_decode", "HTTP export paging", "413 retry halving", "SMB mount", "fileread"]
timestamp: 2026-12-20T09:06:21.867824+00:00
source: agentmemory
session_id: local-00c06599f5a0ef2e3cf07aceb210b353359725326315e56a7089d3e9a64b60af
importance: 7
confidence: 1
---
# Summary

Reading the script documents how nightly AgentMemory data is exported and moved to pve.local for the OKF bundle build. It shows a direct file-based KV read as the fast primary path with a slower HTTP export fallback and strict failure/success output contracts for cron delivery. The detail matters for debugging future export or auth failures.

## Facts
- mirror-okf.sh mirrors the local AgentMemory service into the OKF bundle; it runs nightly via Hermes cron on mini.local as a split-run: this half exports the corpus then streams merged JSON to pve.local, where mirror-okf-remote.sh builds the bundle and commits it.
- The bundle lives on pve's ZFS dataset at /beta/ai, which mini only sees over SMB; building it locally would cost 162-438 ms/file (~3-4.5 h) versus ~0.2 ms/file on pve.
- Export path is AgentMemory v0.9.33 (verified 2026-12-15): PRIMARY reads the iii file-based KV store directly at ~/data/agentmemory/data/state_store.db/mem%3A<scope>.bin — one JSON object keyed by id plus an 8-byte trailer, parsed with JSONDecoder.raw_decode; scopes needed by okf-bridge.py are sessions, mem:obs:<sessionId>, memories, and graph:nodes; corpus export takes ~7 s and was verified object-for-object identical to the HTTP export page.
- FALLBACK when the store is unreadable: GET /agentmemory/export, the only method in v0.9.33 (POST returns 405); responses are frame-guarded at ~60 MiB (413). Paging uses ?collections=sessions&maxSessions=N&offset=M and ?collections=<name>&collectionLimit=N&collectionOffset=M; on 413 the page limit is halved and retried at the same offset. Fallback is slow (~12-80 s per call) because the server collectAll()s every collection on every call.
- Failure contract: hard failures print a line starting with AUTH_FAILED / EXPORT_FAILED / BRIDGE_FAILED and exit 1 so cron notifies the user; success prints exactly one of COMMITTED_AND_PUSHED / COMMITTED_LOCAL_ONLY / NO_CHANGES, optionally followed by PARENT_POINTER_BUMPED.
- Config: B=http://127.0.0.1:3111, PVE=${PVE:-davec@pve.local}, REMOTE_HOOKS=/beta/ai/agentmemory-hooks, AM_STORE_DIR default $HOME/data/agentmemory/data/state_store.db, CHUNK=1000 (fallback sessions per page), COLL_LIMIT=10000 (rows per collection page), MAX_EXPORT_TRIES=3, EXPORT_TIMEOUT=300.
- Secret is read robustly with grep '^AGENTMEMORY_SECRET=' ~/.agentmemory/.env | tail -1 | cut -d= -f2- because the .env historically has a placeholder line first and the real secret second; an empty value prints AUTH_FAILED and exits 1.
- mktemp templates must have trailing X's: macOS/BSD mktemp does not substitute mid-name X's and returns the literal path, which caused EEXIST failures in the 2026-09-18 run.

## Concepts
- AgentMemory
- OKF bundle
- Hermes cron
- file-based KV store
- JSONDecoder.raw_decode
- HTTP export paging
- 413 retry halving
- SMB mount
- ZFS dataset

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`

_Importance: 7 · Confidence: 1_
