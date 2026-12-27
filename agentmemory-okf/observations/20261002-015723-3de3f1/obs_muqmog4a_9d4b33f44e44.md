---
type: CommandRun
title: Python environment diagnostic across pyenv, uv, and hermes
description: execute_code ran terminal checks for pyenv versions, uv tools/pythons, orphan metadata, hermes footprint, and disk usage
resource: agentmemory://observation/obs_muqmog4a_9d4b33f44e44
tags: ["pyenv", "uv package manager", "Python virtual environment", "hermes agent", "shell PATH configuration", ".python-version", "commandrun"]
timestamp: 2026-10-02T07:14:52.951800+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

A diagnostic Python script inspected the local Python environment via pyenv, uv, and hermes-managed tooling. It revealed version mismatches across .python-version files, installed uv tools (including impacket security utilities), orphaned/tilded dist-info metadata in the pyenv 3.13.2 site-packages, and confirmed hermes tooling is installed but not yet wired into shell config PATH. The venv discovery command timed out, indicating a large or slow filesystem search.

## Facts
- PYENV_VERSION=3.13.2; .python-version files exist at ~/.python-version (3.13.2), ~/Camera Grid/.python-version (3.13), and ~/.hermes/hermes-agent/.python-version (3.14), showing version drift across locations
- uv tools installed include aider-chat v0.82.2, basic-memory v0.23.2, and impacket v0.13.1 with many scripts
- uv python list shows hermes-managed Python 3.14.7 at .hermes/tools/python-3.14.7+202****0901-darwin-arm64/ plus pyenv 3.13.2 and homebrew Python 3.14/3.13
- Orphan scan found ~equests-2.34.2.dist-info (tilded turd) in /Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages/, printed twice
- Hermes venv exists at ~/.hermes/installs/977a2b64e85cdb79/environments/19ec23bd331c4f55a444aa2ba4fad79b/venv
- No hermes PATH injection found in ~/.zshrc, ~/.zshenv, or ~/.zprofile
- The venvs find command timed out after 180s
- Disk /: 1.8Ti total, 13Gi used, 348Gi available, 4% usage

## Concepts
- pyenv
- uv package manager
- Python virtual environment
- hermes agent
- shell PATH configuration
- .python-version

## Files
- `/Users/davec/.zshrc`
- `/Users/davec/.zshenv`
- `/Users/davec/.zprofile`
- `/Users/davec/.python-version`
- `/Users/davec/.hermes/hermes-agent/.python-version`
- `/Users/davec/.pyenv/versions/3.13.2/`

_Importance: 5 · Confidence: 1_
