---
type: file_edit
title: Added YAML_VENV variable to tq_switch.sh
description: post_tool_call patch on shell script
resource: agentmemory://observation/obs_mta73qp8_ac96f52e4dca
tags: ["shell script patch", "venv configuration", "tq_switch.sh", "file_edit"]
timestamp: 2026-08-26T14:34:51.498582+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

A patch edit inserted a new YAML_VENV variable and explanatory comments into tq_switch.sh, separating the Python venv for TurboQuant serve from the venv used for safe config.yaml edits. The change preserves existing VENV and LA variables while clarifying each environment's role.

## Facts
- Modified /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh via patch mode replace
- Added YAML_VENV=/Users/davec/.hermes/hermes-agent/.venv/bin/python for ruamel.yaml config edits
- Added inline comments documenting VENV and YAML_VENV purposes
- Patch succeeded with success=true and no lint available for .sh files

## Concepts
- shell script patch
- venv configuration
- tq_switch.sh

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
