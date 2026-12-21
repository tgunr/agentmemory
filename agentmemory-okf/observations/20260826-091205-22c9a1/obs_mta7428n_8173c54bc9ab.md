---
type: file_edit
title: Replace VENV with YAML_VENV in tq_switch.sh
description: Patch applied to switch shell variable used for Python venv
resource: agentmemory://observation/obs_mta7428n_8173c54bc9ab
tags: ["shell scripting", "virtual environment", "patch edit", "file_edit"]
timestamp: 2026-08-26T14:35:06.452270+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

A patch edit replaced the shell variable $VENV with $YAML_VENV in tq_switch.sh at line 51, changing which Python virtual environment is invoked for the embedded Python script. The operation succeeded and no linting was performed because there is no linter configured for shell scripts.

## Facts
- Changed "$VENV" to "$YAML_VENV" in /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- Patch mode: replace, applied at line 51
- Lint status: skipped (no linter for .sh files)
- Operation succeeded; diff shows only the variable substitution

## Concepts
- shell scripting
- virtual environment
- patch edit

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
