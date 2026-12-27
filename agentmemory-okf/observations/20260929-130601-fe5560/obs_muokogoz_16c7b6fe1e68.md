---
type: CommandRun
title: Debug script failed: missing ruamel module
description: Python debug execution in hermes-agent project
resource: agentmemory://observation/obs_muokogoz_16c7b6fe1e68
tags: ["Python import error", "Missing dependency", "ruamel.yaml", "commandrun"]
timestamp: 2026-09-30T20:43:22.111732+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

A debug script was created and executed to trace session creation and prompt handling in the Hermes agent TUI gateway. The run failed immediately at import time because the ruamel.yaml package is not installed in the project's virtual environment, preventing any of the debug logic from running. The dependency chain originates from hermes_state.py down through hermes_cli/config.py which imports hermes_yaml which requires ruamel.

## Facts
- Debug script written to /Users/davec/.hermes/hermes-agent/_dbg_bang.py to test "!echo hello-bang" prompt submission
- Execution failed with ModuleNotFoundError: No module named 'ruamel'
- Import chain: hermes_state.py -> hermes_state_common.py -> context_compressor.py -> auxiliary_client.py -> credential_pool.py -> hermes_cli/config.py -> hermes_yaml.py -> ruamel.yaml
- Exit code was 0, but stdout contained the traceback; stderr empty
- Script attempted to create a desktop session and submit a prompt, emitting frames via server._emit

## Concepts
- Python import error
- Missing dependency
- ruamel.yaml

## Files
- `/Users/davec/.hermes/hermes-agent/_dbg_bang.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state.py`
- `/Users/davec/.hermes/hermes-agent/hermes_yaml.py`

_Importance: 3 · Confidence: 1_
