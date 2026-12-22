---
type: discovery
title: Hermes agent processes and interpreter layout discovered
description: Terminal command listing hermes processes and pip locations across Python interpreters
resource: agentmemory://observation/obs_mtberajx_315b4e1aac9d
tags: ["Python interpreter discovery", "hermes-agent process layout", "pip package location", "tui_gateway", "discovery"]
timestamp: 2026-08-27T10:56:53.799134+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command revealed that Hermes is running from multiple Python interpreters: a hermes serve process under pyenv Python 3.13.2, a hermes_cli serve process under the hermes-agent venv, and several tui_gateway.entry processes under miniconda Python 3.13. The hermes-agent package version 0.18.2 is present in all three interpreters, indicating a multi-environment setup that may need consolidation.

## Facts
- Hermes serve process (PID 50694) runs under /Users/davec/.pyenv/versions/3.13.2/bin/python3.13 with --isolated flag
- Hermes CLI serve process (PID 81021) runs under /Users/davec/.hermes/hermes-agent/venv/bin/python
- Multiple tui_gateway.entry processes run under /opt/homebrew/Caskroom/miniconda/base/bin/python3.13
- hermes-agent version 0.18.2 is installed in miniconda, pyenv 3.13.2, and system python3 (resolves to pyenv)
- pip locations: miniconda site-packages, pyenv 3.13.2 site-packages

## Concepts
- Python interpreter discovery
- hermes-agent process layout
- pip package location
- tui_gateway

## Files
- `/Users/davec/.pyenv/versions/3.13.2/bin/python3.13`
- `/opt/homebrew/Caskroom/miniconda/base/bin/python3.13`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `/opt/homebrew/Caskroom/miniconda/base/lib/python3.13/site-packages`
- `/Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages`

_Importance: 5 · Confidence: 1_
