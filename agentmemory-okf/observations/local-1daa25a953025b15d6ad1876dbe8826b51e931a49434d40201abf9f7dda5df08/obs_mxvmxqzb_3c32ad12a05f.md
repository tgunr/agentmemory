---
type: FileRead
title: Read nightly OKF rebuild and AgentMemory indexing script
description: Inspected shell script that rebuilds the unified OKF bundle and indexes conversations nightly.
resource: agentmemory://observation/obs_mxvmxqzb_3c32ad12a05f
tags: ["OKF bundle", "AgentMemory indexing", "nightly cron script", "setsid nohup detachment", "content hash deduplication", "basic-memory notes", "Kilo tasks", "Hermes state.db", "fileread"]
timestamp: 2026-12-20T09:20:04.823003+00:00
source: agentmemory
session_id: local-1daa25a953025b15d6ad1876dbe8826b51e931a49434d40201abf9f7dda5df08
importance: 2
confidence: 1
---
# Summary

A nightly shell script rebuilds a unified OKF bundle from Kilo and Hermes data, runs external adapters, and starts detached indexing into AgentMemory. It also distills AgentMemory summaries into basic-memory notes, with skips for no-index mode, an already-running indexer, and unchanged documents. This matters because indexing is slow and must survive foreground timeouts.

## Facts
- The file is /home/davec/.hermes/scripts/nightly_okf_index.sh, 35 lines, 1674 bytes, and not truncated or binary.
- The Bash script uses set -u and writes timestamped log entries to $HOME/data/okf/nightly.log, creating the log directory if needed.
- Step 1 runs python3 $HOME/.hermes/scripts/consolidate_conversations.py to rebuild the unified OKF bundle from live Kilo tasks and Hermes state.db.
- Step 1b runs python3 $HOME/.hermes/scripts/chatgpt_to_okf.py and python3 $HOME/.hermes/scripts/abacus_to_okf.py as idempotent external-platform adapters, with raw archive fallback when sources fail.
- Step 2 indexes the bundle with python3 $HOME/.hermes/scripts/okf_to_agentmemory.py --bundle $HOME/data/okf/bundle, skipping unchanged content via content hash.
- Indexing is skipped when HERMES_OKF_NO_INDEX=1 or when an okf_to_agentmemory.py process for the bundle is already running; otherwise it starts detached with setsid nohup so a 10-minute caller timeout cannot SIGTERM it, with per-document progress saved.
- Step 3 runs python3 $HOME/.hermes/scripts/am_to_basic_memory.py to distill AgentMemory session summaries into human-readable basic-memory notes, idempotent by am_session id for the basic-memory daemon.

## Concepts
- OKF bundle
- AgentMemory indexing
- nightly cron script
- setsid nohup detachment
- content hash deduplication
- basic-memory notes
- Kilo tasks
- Hermes state.db

## Files
- `/home/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 2 · Confidence: 1_
