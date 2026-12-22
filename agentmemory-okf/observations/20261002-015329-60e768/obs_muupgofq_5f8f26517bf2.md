---
type: CommandRun
title: Python3 interpreter resolution across login/non-login shells
description: Terminal command probing python3 PATH resolution and Hermes agent config scripts
resource: agentmemory://observation/obs_muupgofq_5f8f26517bf2
tags: ["Python interpreter resolution", "shell login PATH differences", "Hermes agent configuration", "commandrun"]
timestamp: 2026-10-05T03:43:54.034520+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to determine which python3 interpreter resolves under different shell contexts (zsh login, bash login, non-login) and inspected ~/.hermes/config.yaml to confirm all 7 action types invoke python3 with their respective scripts. Results show significant interpreter divergence across shells (3.9.6, 3.13.2, 3.14.7), which matters for consistent Hermes agent execution. Command triggered a HIGH security flag for nested executable body but was auto-approved.

## Facts
- zsh -lc resolves bare python3 to /usr/bin/python3 → Python 3.9.6
- bash -lc resolves bare python3 to /Users/davec/.pyenv/shims/python3 → Python 3.13.2
- Non-login gateway/desktop env resolves python3 to /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3 → Python 3.14.7
- /usr/bin/python3 is Python 3.9.6; Hermes agent venv at /Users/davec/.hermes/hermes-agent/.venv/bin/python3 is Python 3.11.11
- All 7 Hermes action types (action, am, classify, session-merge, session-move, session-transfer, token-audit) use lead token "python3" in ~/.hermes/config.yaml
- Scripts referenced: action.py, am.py, classify.py, session_move.py, session_move.py, transfer_session.py, token_audit.py
- Command was flagged by security scan as HIGH risk (nested executable body unresolved) and auto-approved by smart approval

## Concepts
- Python interpreter resolution
- shell login PATH differences
- Hermes agent configuration

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
