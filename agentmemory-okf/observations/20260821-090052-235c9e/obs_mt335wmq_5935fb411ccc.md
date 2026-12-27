---
type: CommandRun
title: Python import fails due to missing yaml module
description: Diagnostic command to locate tui_gateway.slash_worker triggered ModuleNotFoundError
resource: agentmemory://observation/obs_mt335wmq_5935fb411ccc
tags: ["Python module import error", "Missing dependency (PyYAML/yaml)", "Import chain traceback", "commandrun"]
timestamp: 2026-08-21T15:10:10.797782+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

A diagnostic command to locate the tui_gateway.slash_worker module failed because the PyYAML dependency is not installed. The import chain traverses slash_worker.py, cli.py, cli_agent_setup_mixin.py, and finally utils.py where 'import yaml' raises ModuleNotFoundError. This indicates a missing runtime dependency that must be resolved before the module can be imported.

## Facts
- Command: python3 -c "import tui_gateway.slash_worker; print(tui_gateway.slash_worker.__file__)"
- Error: ModuleNotFoundError: No module named 'yaml' in /Users/davec/.hermes/hermes-agent/utils.py line 15
- Import chain: slash_worker.py → cli.py → cli_agent_setup_mixin.py → utils.py → import yaml
- Project root: /Users/davec/.hermes/hermes-agent/
- Exit code was 0 despite the Python exception being printed

## Concepts
- Python module import error
- Missing dependency (PyYAML/yaml)
- Import chain traceback

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py`
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_agent_setup_mixin.py`
- `/Users/davec/.hermes/hermes-agent/utils.py`

_Importance: 4 · Confidence: 1_
