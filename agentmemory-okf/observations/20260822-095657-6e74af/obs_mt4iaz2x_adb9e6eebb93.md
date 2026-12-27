---
type: CommandRun
title: Extracted quick_commands from all Hermes profiles
description: Shell loop printed quick_commands sections from ~/.hermes/profiles/*/config.yaml
resource: agentmemory://observation/obs_mt4iaz2x_adb9e6eebb93
tags: ["Hermes profiles", "quick_commands", "YAML configuration", "model routing", "session transfer", "project management", "commandrun"]
timestamp: 2026-08-22T15:01:47.669918+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

A shell loop extracted quick_commands from each Hermes profile's config.yaml, revealing shared CLI shortcuts (route, session-transfer) plus profile-specific commands for project management, session moves, and model swapping. This maps the available quick commands across the ai, cc, default, develop, ollama, and personal profiles.

## Facts
- Command iterated over ~/.hermes/profiles/*/ directories and extracted quick_commands from each config.yaml using awk
- Profiles observed: ai, cc, default, develop, ollama, personal (output truncated at 120 lines)
- route command exists in all profiles: python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py "$1" (type: slash)
- session-transfer command exists in all profiles: python3 ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py $1 $2 $3 (type: exec)
- cc and develop profiles include project-list, project-stats, project-detect via ~/.hermes/skills/productivity/projects/scripts/projects.py
- cc and develop profiles include session-merge and session-move via ~/.hermes/session_move.py
- ai profile additionally defines llamacpp-swap via ~/.hermes/scripts/swap-llamacpp-model.sh
- default and personal profiles show slightly indented/wrapped YAML formatting but same commands

## Concepts
- Hermes profiles
- quick_commands
- YAML configuration
- model routing
- session transfer
- project management

## Files
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/personal/config.yaml`
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`
- `~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py`
- `~/.hermes/session_move.py`
- `~/.hermes/skills/productivity/projects/scripts/projects.py`
- `~/.hermes/scripts/swap-llamacpp-model.sh`

_Importance: 5 · Confidence: 1_
