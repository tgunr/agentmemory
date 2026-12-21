---
type: task
title: Rename agentmemory-kilo-hooks dir and scripts for mirror pagination
description: post_tool_call hook updating todo list with 6-item migration plan
resource: agentmemory://observation/obs_mt5krs81_982cb61c0b35
tags: ["directory rename", "script rename", "API pagination", "JSON chunked merge", "HTTP 500 avoidance", "Hermes references", "okf_bridge.py", "okf-bridge.py", "task"]
timestamp: 2026-08-23T08:58:37.341546+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 5
confidence: 1
---
# Summary

A todo list was updated via the post_tool_call hook to track a directory and script rename migration for the agentmemory-hooks project. The immediate task is renaming the parent directory from agentmemory-kilo-hooks to agentmemory-hooks, followed by renaming two internal scripts and rewriting mirror-okf.sh to paginate the export endpoint to avoid HTTP 500 errors.

## Facts
- Todo 1 in progress: rename /Volumes/AI/agentmemory-kilo-hooks to agentmemory-hooks via mv
- Todo 2 pending: rename okf_mirror.sh to mirror-okf.sh and okf_bridge.py to okf-bridge.py inside the directory
- Todo 3 pending: rewrite mirror-okf.sh to paginate /agentmemory/export with chunked JSON merge to avoid HTTP 500
- Todo 4 pending: re-point all Hermes references (skills, scripts, cron prompt path) to new names
- Todo 5 pending: Option 1 - run mirror end-to-end to verify export-500 is resolved
- Todo 6 pending: Option 2 - fix mem::export to chunk all scopes, rebuild, restart, re-verify
- Summary: 6 total, 1 in progress, 5 pending, 0 completed

## Concepts
- directory rename
- script rename
- API pagination
- JSON chunked merge
- HTTP 500 avoidance
- Hermes references
- okf_bridge.py
- okf-bridge.py
- mirror-okf.sh

## Files
- `/Volumes/AI/agentmemory-kilo-hooks`
- `agentmemory-hooks`
- `okf_mirror.sh`
- `mirror-okf.sh`
- `okf_bridge.py`
- `okf-bridge.py`

_Importance: 5 · Confidence: 1_
