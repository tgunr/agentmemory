---
type: CommandRun
title: Inspect Hermes configuration
description: Parsing config.yaml for quick_commands and profiles
resource: agentmemory://observation/obs_mtbck9h4_9bd45661175e
tags: ["CLI configuration", "shell script automation", "turboquant", "tq_switch.sh", "commandrun"]
timestamp: 2026-08-27T09:55:26.580330+00:00
source: agentmemory
session_id: 20260826_163518_0d6116
importance: 4
confidence: 1
---
# Summary

The user ran a python snippet to inspect the Hermes configuration file. This revealed the existence of specialized 'turboquant' (tq) execution commands managed via a shell script.

## Facts
- Quick commands include several 'tq' prefixed shell scripts
- tq-related commands: tq14, tq27, tq08, and tq-stop
- All tq commands execute /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh with specific arguments
- No active profile or gateway service name is currently configured

## Concepts
- CLI configuration
- shell script automation
- turboquant
- tq_switch.sh

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
