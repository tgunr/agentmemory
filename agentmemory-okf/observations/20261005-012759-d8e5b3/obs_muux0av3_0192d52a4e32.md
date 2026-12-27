---
type: CommandRun
title: Hermes session database diagnostic query
description: Ran SQLite analytics and disk usage checks against ~/.hermes/state.db
resource: agentmemory://observation/obs_muux0av3_0192d52a4e32
tags: ["SQLite session analytics", "database querying", "topic clustering", "disk usage analysis", "commandrun"]
timestamp: 2026-10-05T07:15:06.876584+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

Executed Python code using hermes_tools terminal to run SQLite queries against ~/.hermes/state.db, analyzing live session counts, duplicate topic clusters (normalized by stripping #N suffixes), dead-model sessions with ≤2 messages and zero API calls, and disk footprint. The output revealed 127 active interactive sessions, several recurring topic clusters with duplicates, significant dead sessions for specific models, and roughly 1.5GB total disk usage across the session store.

## Facts
- 127 live interactive sessions (archived=0, source in desktop/tui/webui/oneshot)
- Topic clusters: Texas Eviction (5), Executing Shell Commands in Hermes (3), Write a single concise git commit messag (2), Hermes Gateway Remote Connection Authent (2), Fix error in task t_9d82b48b (2), Enable shell command execution with (2), Add gradient solid and outline modes t (2)
- Dead-model residue: Qwen3.8-27B-tq4-g64 has 25 sessions with 0 API calls; Qwen3.5-0.8B-BF16 has 22 sessions with 0 calls; nousresearch/hermes-3-llama-3.1-405b:free has 16 sessions with 0 calls
- Disk usage: state.db 919M, state.db.1.db 212M, sessions directory 372M

## Concepts
- SQLite session analytics
- database querying
- topic clustering
- disk usage analysis

## Files
- `~/.hermes/state.db`
- `~/.hermes/state.db.1.db`
- `~/.hermes/sessions`

_Importance: 5 · Confidence: 1_
