---
type: CommandRun
title: Configured hermes quick_command tq08
description: Set exec quick command to run tq_switch.sh with argument 8
resource: agentmemory://observation/obs_mta06jlg_fee8f7c6f9cd
tags: ["hermes CLI configuration", "quick_commands", "shell script execution", "commandrun"]
timestamp: 2026-08-26T11:21:04.945163+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 4
confidence: 1
---
# Summary

A hermes CLI config command added a quick_command named tq08 that executes a shell script with argument 8. The write succeeded and the config value was verified in /Users/davec/.hermes/config.yaml.

## Facts
- Set quick_commands.tq08 to {"type": "exec", "command": "bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 8"} in /Users/davec/.hermes/config.yaml
- Command exited with code 0
- Verification output confirmed type: exec and command: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 8

## Concepts
- hermes CLI configuration
- quick_commands
- shell script execution

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
