---
type: discovery
title: Python environment and package investigation
description: Investigating the origin and usage of specific Python packages and versions
resource: agentmemory://observation/obs_muqnk50p_bb0430d992d5
tags: ["python environment", "pyenv", "site-packages", "LaunchAgents", "python version management", "discovery"]
timestamp: 2026-10-02T07:39:31.558358+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

The agent investigated the source of the 'telegram' and 'pyfiglet' packages and checked for their usage in cron or launch agents. It also mapped out the Python versioning across the system, discovering discrepancies between the shell environment and various project-specific .python-version pins.

## Facts
- Python 3.13.2 is the current shell PYENV_VERSION.
- Packages 'pyfiglet' and 'telegram' are installed in ~/.local/lib/python3.13/site-packages.
- The launch agent 'ai.hermes.gateway.plist' references pyenv.
- .python-version files: HOME uses 3.13.2, Camera Grid uses 3.13, hermes-agent uses 3.14.

## Concepts
- python environment
- pyenv
- site-packages
- LaunchAgents
- python version management

## Files
- `~/.local/lib/python3.13/site-packages`
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`
- `~/.python-version`
- `~/Camera Grid/.python-version`
- `~/.hermes/hermes-agent/.python-version`

_Importance: 5 · Confidence: 1_
