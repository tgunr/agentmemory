---
type: discovery
title: Investigate pyenv and hermes_agent dependency pollution
description: Checking if gateway or other venvs depend on a global pyenv 3.13.2 installation
resource: agentmemory://observation/obs_muqnike6_fd89a69e6453
tags: ["pyenv dependency pollution", "virtual environment isolation", "python version pinning", "site-packages pollution", "discovery"]
timestamp: 2026-10-02T07:38:18.171469+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 6
confidence: 1
---
# Summary

The execution diagnostic script investigated whether the system's gateway and specific virtual environments were inadvertently depending on a polluted global pyenv 3.13.2 installation. Results confirm that the gateway uses its own hermes_agent installation in a 3.14 venv, but a global 3.13.2 environment is heavily used/polluted and pinned at the user home level.

## Facts
- The gateway's python environment uses a local site-package for hermes_agent (python 3.14), not the global pyenv version.
- The global pyenv 3.13.2 site-packages directory is 2.5G, indicating significant pollution.
- The user's home directory has a .python-version pinning to 3.13.2.
- The hermes-agent project pins to 3.14 via .python-version.
- Checked for pyenv references in LaunchAgents, crontab, and shell RC files.
- Memory-server, git-auto-commit, and basic-memory-backfill venvs appear independent of the global 3.13.2 site-packages.

## Concepts
- pyenv dependency pollution
- virtual environment isolation
- python version pinning
- site-packages pollution

## Files
- `~/.python-version`
- `~/.hermes/hermes-agent/.python-version`
- `~/.zshenv`
- `~/.pyenv/versions/3.13.2/lib/python3.13/site-packages`

_Importance: 6 · Confidence: 1_
