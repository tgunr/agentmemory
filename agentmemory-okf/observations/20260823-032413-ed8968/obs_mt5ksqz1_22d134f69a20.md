---
type: task
title: Todo list update: agentmemory-hooks refactor and export-500 fix
description: Post-tool-call observation from todo tool with 6 tasks tracking directory rename, script rewrite, and Hermes ref re-pointing
resource: agentmemory://observation/obs_mt5ksqz1_22d134f69a20
tags: ["todo task management", "directory rename (mv)", "Hermes refs re-pointing", "mirror-okf.sh pagination", "agentmemory/export chunked JSON merge", "export-500 error fix", "task"]
timestamp: 2026-08-23T08:59:22.376933+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 5
confidence: 1
---
# Summary

The todo tool updated a 6-item task list tracking the refactor of agentmemory-kilo-hooks to agentmemory-hooks, including script renames, a mirror-okf.sh rewrite to paginate /agentmemory/export and avoid 500 errors, and re-pointing Hermes references. Three tasks are complete, one is in progress (Hermes ref re-pointing), and two remain pending (end-to-end mirror verification and Option 2 mem::export chunking fix).

## Facts
- Task 1 completed: Rename /Volumes/AI/agentmemory-kilo-hooks -> agentmemory-hooks (mv dir)
- Task 2 completed: Rename okf_mirror.sh -> mirror-okf.sh and okf_bridge.py -> okf-bridge.py inside the dir
- Task 3 completed: Rewrite mirror-okf.sh to paginate /agentmemory/export (chunked, merge JSON, avoid 500)
- Task 4 in_progress: Re-point all Hermes refs (skills, scripts, cron prompt path) to new names
- Task 5 pending: Run the mirror end-to-end to verify export-500 is gone (Option 1)
- Task 6 pending: Option 2: fix mem::export to chunk all scopes + rebuild + restart + re-verify
- Summary: total=6, pending=2, in_progress=1, completed=3, cancelled=0

## Concepts
- todo task management
- directory rename (mv)
- Hermes refs re-pointing
- mirror-okf.sh pagination
- agentmemory/export chunked JSON merge
- export-500 error fix

## Files
- `/Volumes/AI/agentmemory-kilo-hooks`
- `/Volumes/AI/agentmemory-hooks`
- `okf_mirror.sh`
- `mirror-okf.sh`
- `okf_bridge.py`
- `okf-bridge.py`
- `/agentmemory/export`

_Importance: 5 · Confidence: 1_
