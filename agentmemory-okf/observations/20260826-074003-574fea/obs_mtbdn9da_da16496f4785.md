---
type: file_write
title: Documented tq_switch.sh double-spawn fix and recovery procedure
description: skill_manage wrote references/tq_switch-double-spawn.md to turboquant-mlx-serving skill
resource: agentmemory://observation/obs_mtbdn9da_da16496f4785
tags: ["double-spawn", "launchctl KeepAlive", "port conflict :8000", "turboquant-mlx.serve", "orphan process", "SSH launchctl I/O error", "file_write"]
timestamp: 2026-08-27T10:25:46.027160+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

A documentation file was written capturing the double-spawn bug in tq_switch.sh where launchctl over SSH returns non-zero despite scheduling the job, causing a second nohup serve process to race for port 8000. The file documents the applied fix (conditional manual start only if port is still free after sleep), the recovery procedure for wedged orphan processes holding 8 GB RSS without a socket, and a critical warning against pkill -f since it matches the agent's own SSH command line and kills the session.

## Facts
- File written: references/tq_switch-double-spawn.md
- Full path: /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/references/tq_switch-double-spawn.md
- Skill: turboquant-mlx-serving
- Action: write_file
- Result: success
- Root cause: launchctl load returns non-zero over SSH even when it schedules the job, causing the || nohup fallback to also start a second serve process racing for :8000
- Fix applied: launchctl load best-effort with || true, sleep 2, then only start manual instance if curl /v1/models still fails
- Warning: Never use pkill -f 'turboquant_mlx.serve' because the SSH command line contains that string and it kills the agent's own session (exit 255)
- Recovery: find serve PIDs via ps/awk, identify port holder via lsof, kill exact PID, let launchd KeepAlive respawn, verify with real chat/completions request not just /v1/models

## Concepts
- double-spawn
- launchctl KeepAlive
- port conflict :8000
- turboquant-mlx.serve
- orphan process
- SSH launchctl I/O error

## Files
- `references/tq_switch-double-spawn.md`
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/references/tq_switch-double-spawn.md`

_Importance: 5 · Confidence: 1_
