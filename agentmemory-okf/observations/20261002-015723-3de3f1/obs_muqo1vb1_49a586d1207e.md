---
type: CommandRun
title: Environment Python/pyenv/gateway diagnostic survey
description: Ran read-only shell checks on pyenv, LaunchAgent gateway, venv, and stale launchers
resource: agentmemory://observation/obs_muqo1vb1_49a586d1207e
tags: ["pyenv", "Python version management", "launchd plist", "console scripts", "venv", "commandrun"]
timestamp: 2026-10-02T07:53:18.779466+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

A read-only diagnostic script surveyed the Python environment to identify the true source of PYENV_VERSION, confirm pyenv and local python-version pin 3.13.2, inspect the hermes gateway LaunchAgent plist and runtime state, verify the backfill venv python resolves, inspect clean_index.py for import/dry-run usage, and catalog stale or orphaned launchers and console scripts under pyenv 3.13.2/bin. This matters because it surfaces a broken pyfiglet launcher and 131 leftover console scripts, likely candidates for cleanup during environment maintenance.

## Facts
- PYENV_VERSION source found at ~/.startup/basic-memory/summary/Systems/uvicorn-daemon-setup.md line 63
- ~/.pyenv/version and ~/.python-version both contain 3.13.2
- ~/.zshrc is a symlink; .python-version resolves to .startup/.zshrc
- LaunchAgent ai.hermes.gateway.plist ProgramArguments runs osascript invoking hermes gateway run; EnvironmentVariables keys are HERMES_HOME, HERMES_SUPERVISED_CHILD, PATH
- Gateway launchctl state: program = /usr/bin/osascript, pid = 75660
- ~/.venvs/basic-memory-backfill/bin/python3 resolves to Python 3.13.2
- clean_index.py imports os, sqlite3, sys; DB from sys.argv[1] or BASIC_MEMORY_DB env; no argparse/dry-run flag
- ~/.local/bin/pyfiglet shebang points to pyenv 3.13.2 python and throws a traceback when executed (stale launcher)
- pyenv 3.13.2/bin has 131 total entries; orphaned console scripts include alembic, black, fastapi, flake8, hermes, hermes-acp, hermes-agent, coverage, ddgs, distro, edge-tts, and others

## Concepts
- pyenv
- Python version management
- launchd plist
- console scripts
- venv

## Files
- `/Users/davec/.startup/basic-memory/summary/Systems/uvicorn-daemon-setup.md`
- `/Users/davec/.pyenv/version`
- `/Users/davec/.python-version`
- `/Users/davec/.zshrc`
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist`
- `/Users/davec/.venvs/basic-memory-backfill/bin/python3`
- `/Users/davec/.hermes/skills/basic-memory-obsidian-backfill/scripts/clean_index.py`
- `/Users/davec/.local/bin/pyfiglet`
- `/Users/davec/.pyenv/versions/3.13.2/bin`

_Importance: 5 · Confidence: 1_
