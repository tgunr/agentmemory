---
type: file_edit
title: Patched turboquant-mlx-serving SKILL.md with double-spawn and pkill warnings
description: Expanded background-process-duplicates bullet with SSH wedge and self-kill traps
resource: agentmemory://observation/obs_mtbdni3v_00c3eca1d5de
tags: ["process supervisor double-spawn", "SSH launchctl I/O error", "wedged orphan process", "pkill -f self-match trap", "turboquant MLX serving", "file_edit"]
timestamp: 2026-08-27T10:25:57.353375+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 6
confidence: 1
---
# Summary

The SKILL.md troubleshooting section was expanded to document two operational traps discovered during turboquant MLX serving: a double-spawn race in tq_switch.sh over SSH that produces a wedged orphan process, and a self-kill hazard where pkill -f matches the agent's own SSH command line. Both include concrete fixes and safe alternatives.

## Facts
- Skill patched: turboquant-mlx-serving SKILL.md (1 replacement, success)
- Added warning: tq_switch.sh double-spawns over SSH — launchctl load I/O-errors but still schedules job, so blind || nohup fallback fires too; two serves race for :8000, one wedges as orphan with ~8 GB RSS and no listening socket
- Fix applied to tq_switch.sh: launchctl load … || true, then start manual nohup only if curl /v1/models on port fails after short sleep
- Reference doc: references/tq_switch-double-spawn.md holds full cause and recovery
- Added warning: NEVER use pkill -f 'turboquant_mlx.serve' — agent's own SSH command line contains that string, so pkill -f matches its own shell and kills the session (exit 255)
- Safe kill methods: exact PID via ps -eo pid,args | awk '$2 ~ /turboquant_mlx\.serve/' + kill, or lsof -tiTCP:8000 -sTCP:LISTEN | xargs kill

## Concepts
- process supervisor double-spawn
- SSH launchctl I/O error
- wedged orphan process
- pkill -f self-match trap
- turboquant MLX serving

## Files
- `SKILL.md`
- `references/tq_switch-double-spawn.md`

_Importance: 6 · Confidence: 1_
