---
type: CommandRun
title: Inspected Hermes quick_command definitions across profiles
description: execute_code probed root and profile config.yaml files for tq* commands
resource: agentmemory://observation/obs_mt9yoqbm_7deea54f41a4
tags: ["YAML configuration", "quick_commands", "profile inheritance", "turboquant", "commandrun"]
timestamp: 2026-08-26T10:39:14.240379+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

An inspection script read YAML config files under ~/.hermes to compare quick_command definitions. It confirmed tq14/tq27 exist in root and ai profiles, while tq08/tq08-stop are present in default and develop but ollama only has the stop variant, indicating inconsistent turboquant command coverage across profiles.

## Facts
- Root ~/.hermes/config.yaml defines quick_commands: route, classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats, project-detect, action, am, llamacpp-swap, tq14, tq27, reset
- Root providers: ollama-launch, apple-fm, llamacpp, kilocode, turboquant
- ai profile tq14 = bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 14; tq27 = same script with 27
- default and develop profiles both define tq08 (tq_switch.sh 8) and tq08-stop (tq_switch.sh stop)
- ollama profile defines only tq08-stop; tq08 is absent

## Concepts
- YAML configuration
- quick_commands
- profile inheritance
- turboquant

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 3 · Confidence: 1_
