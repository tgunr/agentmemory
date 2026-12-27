---
type: CommandRun
title: Python interpreter compatibility check and pin decision
description: Ran /tmp/qc-seven2.py to validate module compilation across Python interpreters
resource: agentmemory://observation/obs_muups4ba_508e8206cde8
tags: ["Python interpreter selection", "module compilation check", "argv[0] replacement", "Python interpreter pinning", "commandrun"]
timestamp: 2026-10-05T03:52:47.825886+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

The qc-seven2.py script performed a compatibility check across four Python interpreters, verifying that seven target modules compile and resolve via find_spec without execution. All interpreters passed for all modules. The script concluded that the minimal required change is replacing argv[0] with the TOOLS Python path (3.14.7), with SYSPY and VENV as acceptable alternatives, and wrote results to /tmp/qc-seven.json.

## Facts
- Tested interpreters: SYSPY Python 3.9.6 (/usr/bin/python3), TOOLS Python 3.14.7 (/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3), VENV Python 3.11.11 (/Users/davec/.hermes/hermes-agent/.venv/bin/python3), PYENV* Python 3.13.2 (measure only, never pin)
- Modules checked: action, am, classify, session-merge, session-move, session-transfer, token-audit
- All modules compiled OK on SYSPY, TOOLS, VENV, and PYENV via in-memory compile + find_spec (nothing executed)
- Static facts: all modules absent under YAML and HERMES columns, no third-party deps
- Decision: minimal edit = replace argv[0] only, pinning TOOLS interpreter as primary target; SYSPY and VENV also acceptable
- Output written to /tmp/qc-seven.json with permissions 0600, no command arguments stored
- Command exited with rc=0

## Concepts
- Python interpreter selection
- module compilation check
- argv[0] replacement
- Python interpreter pinning

## Files
- `/tmp/qc-seven2.py`
- `/tmp/qc-seven.json`
- `/usr/bin/python3`
- `/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3`
- `/Users/davec/.hermes/hermes-agent/.venv/bin/python3`

_Importance: 5 · Confidence: 1_
