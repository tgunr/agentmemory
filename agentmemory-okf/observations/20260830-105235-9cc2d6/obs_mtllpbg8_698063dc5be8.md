---
type: discovery
title: Hermes quick_commands configuration retrieved
description: Terminal command hermes config get quick_commands
resource: agentmemory://observation/obs_mtllpbg8_698063dc5be8
tags: ["hermes quick_commands", "命令配置", "AgentMemory", "discovery"]
timestamp: 2026-09-03T14:09:00.723176+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Retrieved the hermes quick_commands YAML configuration, revealing shortcuts for routing, classification, optimization, session management, project operations, and AgentMemory queries. The commands map to Python scripts in ~/.hermes skills and scripts directories, mostly using exec type with positional arguments.

## Facts
- 11 quick commands configured: route, classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats, project-detect, action, am
- All commands are type exec and invoke python3 scripts under ~/.hermes/
- session-transfer passes $1 $2 $3 arguments to transfer_session.py
- session-merge and session-move call session_move.py with merge/move subcommands
- project-* commands call projects.py with list/stats/detect subcommands
- am command supports search/status/remember/recall/grep for AgentMemory
- Exit code 0, no errors

## Concepts
- hermes quick_commands
- 命令配置
- AgentMemory

## Files
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py`
- `~/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/scripts/session_move.py`
- `~/.hermes/skills/productivity/projects/scripts/projects.py`
- `~/.hermes/scripts/action.py`
- `~/.hermes/scripts/am.py`

_Importance: 4 · Confidence: 1_
