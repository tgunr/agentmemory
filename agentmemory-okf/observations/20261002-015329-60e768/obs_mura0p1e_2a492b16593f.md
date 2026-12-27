---
type: CommandRun
title: Verified quick_commands configuration for bare python3 usage
description: Ran /tmp/hermes-verify-quickcmd.py to audit command entries
resource: agentmemory://observation/obs_mura0p1e_2a492b16593f
tags: ["quick_commands configuration audit", "bare python3 vs venv python3", "commandrun"]
timestamp: 2026-10-02T18:08:15.551571+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

Ran a verification script to audit quick_commands configuration, finding 42 total command entries with 18 using bare python3 and none using /venv/bin/python3. Ten distinct scripts are affected, indicating a potential issue with virtual environment activation not being applied consistently across command definitions.

## Facts
- Total command entries: 42
- Entries starting with bare python3: 18
- Entries using /venv/bin/python3: 0
- 10 distinct scripts affected: action.py, am.py, classify.py, optimize.py, projects.py, router.py, session_move.py, switch.py, token_audit.py, transfer_session.py
- quick_commands.optimize raw command: python3 ~/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1", type: exec

## Concepts
- quick_commands configuration audit
- bare python3 vs venv python3

## Files
- `/tmp/hermes-verify-quickcmd.py`

_Importance: 5 · Confidence: 1_
