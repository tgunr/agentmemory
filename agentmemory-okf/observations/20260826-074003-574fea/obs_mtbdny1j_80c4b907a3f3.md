---
type: file_edit
title: Updated background process cleanup in turboquant-mlx-serving SKILL.md
description: Replaced pkill -f with exact PID cleanup instructions
resource: agentmemory://observation/obs_mtbdny1j_80c4b907a3f3
tags: ["process management", "pkill safety", "exact PID cleanup", "SKILL.md documentation", "file_edit"]
timestamp: 2026-08-27T10:26:18.003207+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

The skill_manage tool patched SKILL.md in the turboquant-mlx-serving skill to replace dangerous process cleanup guidance. It removed the recommendation to use `pkill -f "turboquant_mlx.serve"` and instead instructs operators to identify the exact PID using `ps`/`awk` and kill only that process, preventing accidental termination of unrelated processes.

## Facts
- Skill name: turboquant-mlx-serving
- File patched: SKILL.md (1 replacement, success=true)
- Old advice: use `pkill -f "turboquant_mlx.serve"` to clean up duplicate background processes
- New advice: find exact PID via `ps -eo pid,args | awk '$2 ~ /turboquant_mlx\.serve/'` then `kill <PID>`; never use `pkill -f` on the serve name
- Change reason: `pkill -f` can match and kill unintended processes; exact PID cleanup is safer

## Concepts
- process management
- pkill safety
- exact PID cleanup
- SKILL.md documentation

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
