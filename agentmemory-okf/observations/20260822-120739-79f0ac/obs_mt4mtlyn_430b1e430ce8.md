---
type: CommandRun
title: Inventory of quick_commands across Hermes configs and profiles
description: YAML scan listing quick_commands keys and types per config file
resource: agentmemory://observation/obs_mt4mtlyn_430b1e430ce8
tags: ["quick_commands", "Hermes config profiles", "YAML configuration", "exec-type custom commands", "会話セッション管理", "session management scripts", "commandrun"]
timestamp: 2026-08-22T17:08:15.598366+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 4
confidence: 1
---
# Summary

A command enumerated quick_commands definitions in the root Hermes config and each profile config to compare their layouts. All entries are exec-type commands pointing to python3 or bash scripts, with route/classify/optimize common to every profile and session/project helpers varying by profile. The output was truncated, so profiles/personal and later keys may be incomplete.

## Facts
- Scanned config.yaml and profiles/*/config.yaml under ~/.hermes using a python3 yaml.safe_load loop
- All quick_commands entries are dicts with type=exec and a command string
- Base ~/.hermes/config.yaml defines: session-merge, session-move, session-transfer, route, action (scripts/action.py "$1"), am (scripts/am.py "$@"), classify, optimize
- profiles/ai adds llamacpp-swap (bash ~/.hermes/scripts/swap-llamacpp-model.sh) on top of route/classify/optimize/session-transfer
- profiles/cc and profiles/develop both define route, classify, optimize, session-merge (session_move.py merge), session-move (session_move.py move), project-list, project-stats, project-detect, session-transfer
- profiles/default and profiles/ollama have only route, classify, optimize, session-transfer
- profiles/personal has route, classify, optimize, project-detect, project-list (output truncated)
- route/classify/optimize point to ~/.hermes/skills/autonomous-ai-agents/ scripts (model-selection, classify)
- session-transfer points to ~/.hermes/skills/rare/session-transfer/scripts/trans...
- project-* commands point to ~/.hermes/skills/productivity/projects/scripts/proje...

## Concepts
- quick_commands
- Hermes config profiles
- YAML configuration
- exec-type custom commands
- 会話セッション管理
- session management scripts

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/personal/config.yaml`
- `~/.hermes/scripts/action.py`
- `~/.hermes/scripts/am.py`
- `~/.hermes/session_move.py`
- `~/.hermes/scripts/swap-llamacpp-model.sh`

_Importance: 4 · Confidence: 1_
