---
type: file_edit
title: Fix ruamel.yaml load/dump to use file objects
description: tq_switch.sh YAML profile configuration update
resource: agentmemory://observation/obs_mta75skl_8f54fdf8d137
tags: ["ruamel.yaml", "YAML file I/O", "shell script", "file_edit"]
timestamp: 2026-08-26T14:36:27.234456+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

Patched tq_switch.sh to read and write YAML config using file objects instead of file path strings with ruamel.yaml, fixing potential API compatibility issues in the embedded Python heredoc block.

## Facts
- Changed d = y.load(p) to with open(p) as f: d = y.load(f)
- Changed y.dump(d, p) to with open(p, "w") as f: y.dump(d, f)
- Patch succeeded with no lint run (no linter for .sh files)
- File path: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh

## Concepts
- ruamel.yaml
- YAML file I/O
- shell script

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
