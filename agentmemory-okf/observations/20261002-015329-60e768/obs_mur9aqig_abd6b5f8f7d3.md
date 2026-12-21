---
type: file_write
title: Created Python interpreter matrix probe script
description: Diagnostic helper to locate a Python environment with yaml, hermes_cli.main, and agent.skill_commands
resource: agentmemory://observation/obs_mur9aqig_abd6b5f8f7d3
tags: ["Python interpreter discovery", "module import probing", "venv environment detection", "PYTHONPATH troubleshooting", "file_write"]
timestamp: 2026-10-02T17:48:04.404598+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

A diagnostic script was created to determine which Python interpreter provides the needed modules for the Hermes CLI. It enumerates likely interpreter locations and probes imports at runtime instead of relying on hard-coded paths. This helps bridge environment or installation gaps by revealing the correct interpreter and PYTHONPATH configuration.

## Facts
- Script written to /tmp/hermes-interp-matrix.py and resolved to /private/tmp/hermes-interp-matrix.py; 1862 bytes written and lint status ok.
- Candidate interpreters are /usr/bin/python3, shutil.which("python3"), venv paths under ~/.hermes/installs/*/environments/*/venv/bin/python3, and ~/.pyenv/versions/*/bin/python3.
- Probes check yaml version, hermes_cli.main import, and agent.skill_commands.scan_skill_commands import, reporting OK, NO, TIMEOUT, or ERR for each interpreter.
- Script also prints the PYTHONPATH environment value and checks whether the hermes or hermes-cli launchers are on PATH, plus hermes_cli directories under ~/.hermes.

## Concepts
- Python interpreter discovery
- module import probing
- venv environment detection
- PYTHONPATH troubleshooting

## Files
- `/tmp/hermes-interp-matrix.py`
- `/private/tmp/hermes-interp-matrix.py`

_Importance: 5 · Confidence: 1_
