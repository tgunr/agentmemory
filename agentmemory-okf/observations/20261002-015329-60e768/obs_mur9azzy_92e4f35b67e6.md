---
type: CommandRun
title: Hermes Python environment compatibility matrix check
description: Ran /tmp/hermes-interp-matrix.py to verify module availability across Python interpreters
resource: agentmemory://observation/obs_mur9azzy_92e4f35b67e6
tags: ["Python environment compatibility", "Hermes CLI module availability", "virtual environment", "commandrun"]
timestamp: 2026-10-02T17:48:16.700193+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

A diagnostic script was executed to determine which Python environments have the required Hermes modules installed. Results show only one virtual environment under ~/.hermes/installs has all required modules (yaml, hermes_cli.main, agent.skill_cmds), while system and pyenv installations are missing critical modules. PYTHONPATH is unset, which could potentially bridge compatibility gaps but is not currently configured.

## Facts
- Script checked 5 Python interpreters for yaml, hermes_cli.main, and agent.skill_cmds availability
- Only /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/19ec23bd331c4f55a444aa2ba4fad79b/venv/bin/python3 had all three modules OK
- System python3 (/usr/bin/python3) had yaml OK but hermes_cli.main and agent.skill_cmds NO
- pyenv Python 3.12.3 and 3.13.2 had all three modules NO
- Hercules Python in /Users/davec/.hermes/tools/python-3.14.7 had yaml NO and hermes_cli/agent.skill_cmds NO
- PYTHONPATH environment variable is None (could bridge the gap but is unset)
- hermes launcher found at /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes; hermes-cli is None on PATH

## Concepts
- Python environment compatibility
- Hermes CLI module availability
- virtual environment

## Files
- `/tmp/hermes-interp-matrix.py`

_Importance: 5 · Confidence: 1_
