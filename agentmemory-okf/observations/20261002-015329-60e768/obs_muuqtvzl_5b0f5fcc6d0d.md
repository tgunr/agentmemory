---
type: CommandRun
title: Inventory of ~/.hermes/config.yaml command entries
description: Ran /tmp/qc-inventory.py to audit shell command definitions in the Hermes config
resource: agentmemory://observation/obs_muuqtvzl_5b0f5fcc6d0d
tags: ["command inventory", "shell command aliasing", "argv0 resolution", "Hermes agent config", "Python interpreter paths", "commandrun"]
timestamp: 2026-10-05T04:22:09.966988+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 3
confidence: 1
---
# Summary

A terminal hook ran /tmp/qc-inventory.py to inventory command definitions in ~/.hermes/config.yaml and echoed the script exit status. The output classified commands into bare and pinned variants and exposed how aliases like action, classify, and session-move map to underlying scripts. This helps verify command routing and Python interpreter consistency in the agent config.

## Facts
- Inventory of ~/.hermes/config.yaml showed 7 command-bare, 12 command-pinned, 0 command-other, 0 comment, and 0 other entries.
- command-bare entries include action.py, am.py, classify.py, session_move.py merge/move, transfer_session.py, and token_audit.py invoked via python3.
- command-pinned entries use absolute python3 paths (/opt/homebrew/Caskroom/miniconda/base/bin/python3, /Users/davec/.hermes/hermes-agent/.venv/bin/python3, /usr/bin/python3) with model-switch switch.py, projects.py, and router.py scripts.
- current argv0 in root lists 7 aliases: action, am, classify, session-merge, session-move, session-transfer, and token-audit.
- Profiles section showed command-bare python3 with an ai profile of 17 commands including router.py, classify.py, optimize.py, transfer_session.py, and session_move.py merge (output truncated).

## Concepts
- command inventory
- shell command aliasing
- argv0 resolution
- Hermes agent config
- Python interpreter paths

## Files
- `/tmp/qc-inventory.py`
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
