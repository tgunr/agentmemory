---
type: CommandRun
title: Kill turboquant serve orphans and verify port 8000
description: Terminal command to clean up orphan processes and check port availability
resource: agentmemory://observation/obs_mtbdhhl7_b44813c97e11
tags: ["process management", "pkill", "orphan process cleanup", "port availability check", "commandrun"]
timestamp: 2026-08-27T10:21:16.744696+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to clean up orphan turboquant MLX serve processes without affecting the gateway, then verify port 8000 is free and no related processes remain. The command exited with code 255 and only produced the initial echo output, indicating it did not complete successfully.

## Facts
- Command attempted to pkill processes matching 'turboquant_mlx.serve' and 'turboquant-serve-vlm'
- Explicitly avoids killing the gateway process
- Includes 3-second sleep after kills before checking port 8000
- Checks port 8000 with lsof -nP -iTCP:8000 -sTCP:LISTEN
- Lists remaining turboquant_mlx processes via ps -eo pid,args
- Command exited with code 255 (failure)
- Only the first echo line appeared in output, indicating incomplete execution

## Concepts
- process management
- pkill
- orphan process cleanup
- port availability check

_Importance: 4 · Confidence: 1_
