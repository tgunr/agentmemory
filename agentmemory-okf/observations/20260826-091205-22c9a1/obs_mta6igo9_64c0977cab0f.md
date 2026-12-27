---
type: CommandRun
title: TurboQuant quick commands found in Hermes config
description: grep of ~/.hermes/profiles/default/config.yaml for tq14/tq27/tq_switch/TurboQuant/quick_commands
resource: agentmemory://observation/obs_mta6igo9_64c0977cab0f
tags: ["TurboQuant", "quick_commands", "shell script configuration", "Hermes profile config", "commandrun"]
timestamp: 2026-08-26T14:18:18.724836+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

A terminal grep searched the Hermes default profile config for TurboQuant-related quick command definitions and found a quick_commands section. It contains entries for tq14, tq27, and a stop command, all invoking tq_switch.sh with numeric arguments or "stop". This confirms how TurboQuant MLX work configurations are wired into the agent's quick command shortcuts.

## Facts
- Line 3 defines quick_commands section in config
- Line 64: command runs tq_switch.sh 8
- Line 65-67: tq14 entry runs tq_switch.sh 14
- Line 68-70: tq27 entry runs tq_switch.sh 27
- Line 73: command runs tq_switch.sh stop
- All commands target /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- grep exit code 0, no errors

## Concepts
- TurboQuant
- quick_commands
- shell script configuration
- Hermes profile config

## Files
- `~/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
