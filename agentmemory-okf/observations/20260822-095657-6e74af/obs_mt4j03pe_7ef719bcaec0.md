---
type: CommandRun
title: Inspected Hermes config quick_commands
description: Read ~/.hermes/config.yaml quick commands and hooks_auto_accept setting
resource: agentmemory://observation/obs_mt4j03pe_7ef719bcaec0
tags: ["Hermes configuration", "quick_commands", "exec shell wrappers", "session transfer and move workflows", "model selection routing", "commandrun"]
timestamp: 2026-08-22T15:21:20.064389+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 2
confidence: 1
---
# Summary

The terminal inspection revealed the default Hermes quick command registry in ~/.hermes/config.yaml. These are exec-based wrappers for session merging, moving, and transfer, model routing, actions, a generic am helper, and classify/optimize utilities, with auto-accept hooks disabled.

## Facts
- Queried ~/.hermes/config.yaml and found quick_commands starting at line 649; hooks_auto_accept is false.
- The quick_commands section spans lines 649-680 and contains exec-type command wrappers.
- session-merge and session-move run python3 ~/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/scripts/session_move.py with merge and move subcommands, type exec.
- session-transfer runs python3 ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py with arguments $1 $2 $3, type exec.
- route runs python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py with "$1", type exec.
- action runs python3 ~/.hermes/scripts/action.py "$1", type exec.
- am is an exec command invoking python3 ~/.hermes/scripts/am.py "$@".
- classify runs python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "$1", type exec.
- optimize runs python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1", type exec.

## Concepts
- Hermes configuration
- quick_commands
- exec shell wrappers
- session transfer and move workflows
- model selection routing

## Files
- `~/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
