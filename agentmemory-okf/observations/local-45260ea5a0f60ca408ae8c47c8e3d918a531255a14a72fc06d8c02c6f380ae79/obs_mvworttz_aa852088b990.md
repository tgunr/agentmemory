---
type: discovery
title: Hermes agent Python environment directory structure
description: Explored ~/.hermes/hermes-agent virtual env and runtime dirs
resource: agentmemory://observation/obs_mvworttz_aa852088b990
tags: ["Python virtual environment", "venv", "Hermes agent runtime", "debugpy", "discovery"]
timestamp: 2026-10-31T17:39:49.315678+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 3
confidence: 1
---
# Summary

A terminal listing command explored the Hermes agent's local Python environment, confirming an isolated virtual environment with standard activation scripts and debugpy, plus a generation-specific runtime Python directory. This establishes the agent's isolated Python environment layout on the user's machine.

## Facts
- Virtual environment exists at /Users/davec/.hermes/hermes-agent/.venv
- Runtime Python directory at /Users/davec/.hermes/hermes-agent/.hermes-runtime/python/generation-1785849147-68211-7e500cd2/
- .venv/bin contains standard activation scripts (activate, activate.bat, activate.fish, activate.ps1, activate.nu, activate_this.py) and debugpy tools
- .hermes-runtime/python/ contains a single generation folder named generation-1785849147-68211-7e500cd2

## Concepts
- Python virtual environment
- venv
- Hermes agent runtime
- debugpy

## Files
- `/Users/davec/.hermes/hermes-agent/.venv`
- `/Users/davec/.hermes/hermes-agent/.hermes-runtime/python/generation-1785849147-68211-7e500cd2/`

_Importance: 3 · Confidence: 1_
