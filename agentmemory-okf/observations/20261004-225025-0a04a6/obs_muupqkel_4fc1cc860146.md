---
type: CommandRun
title: Python yaml import check across candidate interpreters
description: Tested importing yaml and AIAgent with PYTHONPATH set to hermes-agent
resource: agentmemory://observation/obs_muupqkel_4fc1cc860146
tags: ["Python virtualenv", "PyYAML", "PYTHONPATH", "module resolution", "commandrun"]
timestamp: 2026-10-05T03:51:35.370613+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

The environment check did not find a working interpreter for importing run_agent because yaml could not be imported in any tested Python, even though PyYAML is listed in the webui virtualenv. This indicates a module-resolution or environment mismatch that needs further investigation before relying on AIAgent.

## Facts
- Tested /Users/davec/.venv/bin/python3, /Users/davec/.hermes/hermes-agent/venv/bin/python3, and /Users/davec/hermes-webui/.venv/bin/python3 with PYTHONPATH=/Users/davec/.hermes/hermes-agent.
- All three interpreters failed with ModuleNotFoundError: No module named 'yaml'.
- /Users/davec/hermes-webui/.venv/bin/python3 reports Python 3.11.11.
- pip list in /Users/davec/hermes-webui/.venv shows PyYAML 6.0.3 installed.
- The terminal command was flagged by the security scan and auto-approved.

## Concepts
- Python virtualenv
- PyYAML
- PYTHONPATH
- module resolution

_Importance: 5 · Confidence: 1_
