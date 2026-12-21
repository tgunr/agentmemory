---
type: FileRead
title: Hermes config quick_commands aliases
description: Read lines 624-688 of /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mtbmoxzm_8b8cd1505bf1
tags: ["Hermes configuration", "quick_commands", "shell exec aliases", "model selection routing", "AgentMemory CLI", "session transfer merge move", "LlamaCpp model swapping", "TurboQuant MLX model switching", "fileread"]
timestamp: 2026-08-27T14:39:01.135212+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 2
confidence: 1
---
# Summary

A read of ~/.hermes/config.yaml exposed the quick_commands section from lines 624-688. It defines shell exec aliases for model routing, classification/optimization, session transfer/move/merge, project inspection, AgentMemory queries, LlamaCpp swapping, TurboQuant MLX model switches, reset, and mini suspend. The file is 1136 lines total and was truncated at line 688, so later aliases may exist beyond offset 689.

## Facts
- The read covered lines 624-688 of a 1136-line config file and was truncated; continuation hint is offset=689.
- quick_commands.route is an exec command running python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py "$1".
- quick_commands.classify and quick_commands.optimize are exec commands using scripts under ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py and optimize.py.
- quick_commands.session-transfer runs ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py with $1 $2 $3; session-merge and session-move run ~/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/scripts/session_move.py with merge or move.
- quick_commands.project-list, project-stats, and project-detect run ~/.hermes/skills/productivity/projects/scripts/projects.py with list, stats, or detect.
- quick_commands.action runs ~/.hermes/scripts/action.py "$1"; quick_commands.am runs ~/.hermes/scripts/am.py "$@" and is described as searching/querying the local AgentMemory instance, with args_hint including search, status, remember, recall, and grep.
- quick_commands.llamacpp-swap runs bash ~/.hermes/scripts/swap-llamacpp-model.sh; tq14, tq27, tq08, and tq-stop run bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh with 14, 27, 8, and stop respectively.
- quick_commands.reset runs hermes session reset; mini-suspend runs bash ~/.hermes/scripts/mini-suspend.sh; the mini-restore key begins near the end of the read but its command was not shown in this truncated slice.

## Concepts
- Hermes configuration
- quick_commands
- shell exec aliases
- model selection routing
- AgentMemory CLI
- session transfer merge move
- LlamaCpp model swapping
- TurboQuant MLX model switching

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
