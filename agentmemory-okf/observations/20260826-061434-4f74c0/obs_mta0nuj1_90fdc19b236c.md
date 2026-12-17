---
type: CommandRun
title: Configure Hermes quick commands
description: Setting up terminal shortcuts for turboquant-mlx-work switch script
resource: agentmemory://observation/obs_mta0nuj1_90fdc19b236c
tags: ["CLI configuration", "quick commands", "shell script automation", "Hermes config", "commandrun"]
timestamp: 2026-08-26T11:34:32.267254+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 5
confidence: 1
---
# Summary

The user configured custom quick commands in the Hermes CLI to streamline switching between different turboquant environments (14 and 27) and stopping processes via a shell script. This automates the execution of the tq_switch.sh script with specific arguments.

## Facts
- Configured 'tq14' to execute bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 14
- Configured 'tq27' to execute bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 27
- Configured 'tq-stop' to execute bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh stop
- Commands were saved to /Users/davec/.hermes/config.yaml

## Concepts
- CLI configuration
- quick commands
- shell script automation
- Hermes config

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
