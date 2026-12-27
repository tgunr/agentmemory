---
type: CommandRun
title: Python import and PYTHONPATH diagnostics in agent directory
description: Investigating sitecustomize/usercustomize and import shadowing under /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_muupre3l_6f8aa8ccc4e0
tags: ["Python import system", "PYTHONPATH environment variable", "sitecustomize / usercustomize", "virtualenv Python", "commandrun"]
timestamp: 2026-10-05T03:52:13.855538+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 3
confidence: 1
---
# Summary

Ran a shell diagnostic to check whether sitecustomize/usercustomize files exist in the Hermes agent directory and whether different PYTHONPATH values affect the ability to import yaml using the project's virtualenv Python. All PYTHONPATH variants succeeded, and no sitecustomize/usercustomize files were found, suggesting no import shadowing or custom site initialization is occurring from that directory.

## Facts
- No sitecustomize.py or usercustomize.py exists in /Users/davec/.hermes/hermes-agent
- PYTHONPATH='' , '/tmp', '/nonexistent-xyz', and '/Users/davec/.hermes/hermes-agent' all allow 'import yaml' to succeed with /Users/davec/.venv/bin/python3
- Agent directory contains Python project files including hermes_agent.egg-info, hermes_bootstrap.py, hermes_constants.py, hermes_logging.py, hermes_platform/, hermes_cli/, gateway/, apps/, and batch_runner.py

## Concepts
- Python import system
- PYTHONPATH environment variable
- sitecustomize / usercustomize
- virtualenv Python

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.venv/bin/python3`

_Importance: 3 · Confidence: 1_
