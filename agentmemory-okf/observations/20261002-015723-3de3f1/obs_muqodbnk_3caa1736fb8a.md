---
type: CommandRun
title: Quarantine stale pyfiglet, rehash pyenv, freeze venvs, verify services
description: Routine recovery/maintenance shell script via hermes_tools.terminal
resource: agentmemory://observation/obs_muqodbnk_3caa1736fb8a
tags: ["pyenv rehash", "virtual environment pip freeze", "launchctl service management", "login shell Python resolution", "pyenv", "venv", "commandrun"]
timestamp: 2026-10-02T08:02:13.182911+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

Executed a multi-step recovery script that quarantined a stale pyfiglet launcher, rehashed the Homebrew-managed pyenv, captured pip freeze snapshots of three recovery venvs, confirmed a clean login-shell Python resolution via miniconda, and verified memory-server and other Hermes services are healthy with no broken dependencies.

## Facts
- Moved stale launcher ~/.local/bin/pyfiglet to backup dir ~/python-backup-20261002 as pyfiglet-launcher.stale (with .bak copy)
- Ran /opt/homebrew/bin/pyenv rehash; 24 shims now present including python3.13, pip3.13, virtualenv
- Froze three venvs (memory-server, git-auto-commit, basic-memory-backfill) to ~/python-backup-20261002; all report 0 pkgs
- Fresh login shell resolves python3 to /opt/homebrew/Caskroom/miniconda/base/bin/python3 (Python 3.13.9); PYENV_VERSION and VIRTUAL_ENV unset
- launchctl shows gitautocommit, gateway, memory-server, basic-memory-obsidian-backfill services; memory-server /openapi.json returns HTTP 200
- pyenv 3.13.2 has 2 installed packages; pip check reports no broken requirements

## Concepts
- pyenv rehash
- virtual environment pip freeze
- launchctl service management
- login shell Python resolution
- pyenv
- venv

## Files
- `~/python-backup-20261002`
- `~/.local/bin/pyfiglet`
- `/opt/homebrew/bin/pyenv`
- `~/.venvs/memory-server`
- `~/.venvs/git-auto-commit`
- `~/.venvs/basic-memory-backfill`

_Importance: 5 · Confidence: 1_
