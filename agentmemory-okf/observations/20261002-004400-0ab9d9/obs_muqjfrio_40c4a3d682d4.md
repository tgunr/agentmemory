---
type: Search
title: File search for state recovery patterns returned 40 matches
description: Searched hermes-agent directory for stale|reclaim|orphan|dispatcher.*startup|recover
resource: agentmemory://observation/obs_muqjfrio_40c4a3d682d4
tags: ["file search", "stale state recovery", "orphan reconnection", "状态恢复", "孤儿处理", "state compaction", "search"]
timestamp: 2026-10-02T05:44:08.972931+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 4
confidence: 1
---
# Summary

A file search was run across the hermes-agent codebase to locate files related to stale state, orphan recovery, dispatcher startup, and reclaim operations. Forty files matched, spanning core state modules (hermes_state_wal.py, hermes_state_profile_repair.py), liveness evals (ws_orphan_reconnect.py), compaction policies, and update pipeline scripts. This surfaces the key files involved in state recovery and orphan handling for further investigation.

## Facts
- Tool: search_files with pattern stale|reclaim|orphan|dispatcher.*startup|recover
- Search path: /Users/davec/.hermes/hermes-agent
- Total count: 40 files matched
- Relevant files include hermes_state_profile_repair.py, hermes_state_wal.py, evals/liveness/ws_orphan_reconnect.py
- Compaction and update pipeline evals also matched: evals/compaction/policies.py, evals/update_pipeline/interrupted_pull_ab.sh

## Concepts
- file search
- stale state recovery
- orphan reconnection
- 状态恢复
- 孤儿处理
- state compaction

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state_profile_repair.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state_wal.py`
- `/Users/davec/.hermes/hermes-agent/evals/liveness/ws_orphan_reconnect.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/policies.py`
- `/Users/davec/.hermes/hermes-agent/evals/update_pipeline/interrupted_pull_ab.sh`

_Importance: 4 · Confidence: 1_
