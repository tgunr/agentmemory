---
type: CommandRun
title: Test model switching script
description: Executing tq_switch.sh to validate service stop/start and model rotation
resource: agentmemory://observation/obs_mt9vtzox_5aee8d387c75
tags: ["model switching", "service management", "automation testing", "commandrun"]
timestamp: 2026-08-26T09:19:20.814312+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

The user attempted to run a comprehensive test suite to verify the reliability of the `tq_switch.sh` script, which handles stopping and switching between different model instances (8, 14, 27). The execution failed early during the stop sequence.

## Facts
- Initial server on port 8000 returned HTTP 200
- The command sequence was interrupted/halted at the "STOP" phase with exit code 255
- Script under test is /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh

## Concepts
- model switching
- service management
- automation testing

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
