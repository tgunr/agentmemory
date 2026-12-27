---
type: FileRead
title: Read nightly OKF index shell script
description: Cron task read /home/davec/.hermes/scripts/nightly_okf_index.sh
resource: agentmemory://observation/obs_my1bel52_8610efbcbf1a
tags: ["nightly cron job", "AgentMemory indexing", "OKF bundle rebuild", "setsid nohup detached process", "idempotent indexing", "HERMES_OKF_NO_INDEX", "fileread"]
timestamp: 2026-12-24T08:43:52.070745+00:00
source: agentmemory
session_id: local-27d30df62c15a304741e6a85d071a8f3c8ce1c184c40fdc349c20f92f3cdd8a4
importance: 5
confidence: 1
---
# Summary

A cron task read the nightly OKF index shell script, which orchestrates rebuilding the Kilo+Hermes bundle, running external platform adapters, detaching the AgentMemory indexer for long-running indexing, and distilling session summaries into basic-memory notes. The script is idempotent and designed to survive foreground call timeouts.

## Facts
- Script path: /home/davec/.hermes/scripts/nightly_okf_index.sh
- Total lines: 35, file size: 1674 bytes, not truncated
- Step 1: runs consolidate_conversations.py to rebuild the unified OKF bundle from live Kilo tasks + Hermes state.db
- Step 1b: runs chatgpt_to_okf.py and abacus_to_okf.py external-platform adapters (idempotent, auto-fallback to raw archives)
- Step 2: launches okf_to_agentmemory.py --bundle $HOME/data/okf/bundle detached via setsid nohup to avoid caller timeout SIGTERM
- Indexing skipped if HERMES_OKF_NO_INDEX=1 or if pgrep finds an already-running indexer
- Step 3: runs am_to_basic_memory.py to distill AgentMemory session summaries into basic-memory notes (idempotent by am_session id)
- All output appended to $HOME/data/okf/nightly.log

## Concepts
- nightly cron job
- AgentMemory indexing
- OKF bundle rebuild
- setsid nohup detached process
- idempotent indexing
- HERMES_OKF_NO_INDEX

## Files
- `/home/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
