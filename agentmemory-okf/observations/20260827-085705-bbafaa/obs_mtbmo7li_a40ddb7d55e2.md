---
type: Search
title: Hermes config quick_commands and turboquant tq aliases
description: Search of /Users/davec/.hermes/config.yaml found quick_commands entries for route and tq switching
resource: agentmemory://observation/obs_mtbmo7li_a40ddb7d55e2
tags: ["Hermes config quick_commands", "turboquant-mlx-work", "tq_switch.sh", "model-selection-routing", "shell command aliases", "search"]
timestamp: 2026-08-27T14:38:26.931983+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 3
confidence: 1
---
# Summary

The search revealed Hermes quick_commands definitions for model-selection routing and TurboQuant MLX workload switching. These entries expose shell-based shortcuts for launching the router and toggling tq_switch.sh configurations, which is relevant to understanding available agent commands and environment switching.

## Facts
- Search pattern was quick_commands|tq_switch|/tq with context 3 and output_mode content; total_count was 26.
- /Users/davec/.hermes/config.yaml contains a quick_commands section starting near line 624, with entries including route, tq14, tq27, reset, tq08, tq-stop, and mini-suspend.
- The route quick_command runs python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py with "$1" passed as an argument.
- tq14, tq27, and tq08 execute bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh with arguments 14, 27, and 8 respectively.
- tq-stop runs bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh stop.
- reset runs hermes session reset and is typed exec; mini-suspend runs bash ~/.hermes/scripts/mini-suspend.sh.

## Concepts
- Hermes config quick_commands
- turboquant-mlx-work
- tq_switch.sh
- model-selection-routing
- shell command aliases

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
