---
type: CommandRun
title: Verification script fails due to missing ruamel.yaml module
description: Ran .venv/bin/python /tmp/hermes-verify-move.py in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mvxvbhk2_78a8c8624a66
tags: ["Python ModuleNotFoundError", "ruamel.yaml dependency missing", "SQLite WAL mode corruption bug", "virtual environment interpreter", "commandrun"]
timestamp: 2026-11-01T13:30:50.397367+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 5
confidence: 1
---
# Summary

A verification script was run using the project's venv python but failed because the 'ruamel' package is not importable, breaking the import chain at hermes_yaml.py. A separate SQLite WAL-mode warning was also emitted, indicating the embedded SQLite runtime is vulnerable to a known corruption bug and should be upgraded.

## Facts
- Exit code 1; ModuleNotFoundError: No module named 'ruamel'
- Import chain: hermes-verify-move.py -> hermes_state_registry -> hermes_state_common -> agent.context_compressor -> agent.auxiliary_client -> agent.credential_pool -> hermes_cli.config -> hermes_yaml.py -> ruamel.yaml
- SQLite 3.47.1 warning: vulnerable to WAL-reset corruption bug, already in WAL mode, upgrade to 3.51.3+ recommended
- Hint: wrong interpreter may be running; activate project venv or invoke its python directly

## Concepts
- Python ModuleNotFoundError
- ruamel.yaml dependency missing
- SQLite WAL mode corruption bug
- virtual environment interpreter

## Files
- `/tmp/hermes-verify-move.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state_registry.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state_common.py`
- `/Users/davec/.hermes/hermes-agent/agent/context_compressor.py`
- `/Users/davec/.hermes/hermes-agent/agent/auxiliary_client.py`
- `/Users/davec/.hermes/hermes-agent/agent/credential_pool.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`
- `/Users/davec/.hermes/hermes-agent/hermes_yaml.py`

_Importance: 5 · Confidence: 1_
