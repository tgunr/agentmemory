---
type: CommandRun
title: Verify yaml package shadowing in Hermes agent directory
description: Ran /tmp/hermes-verify-shadow.py to check for import shadowing
resource: agentmemory://observation/obs_muupu14t_e813944fc099
tags: ["Python import shadowing", "sitecustomize", "PYTHONPATH", "package resolution", "commandrun"]
timestamp: 2026-10-05T03:54:17.018570+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

The verification script confirmed that the yaml package imports correctly from the virtual environment site-packages and is not shadowed by local files in the Hermes agent directory. Despite multiple yaml-named files existing in the agent's desktop app distribution and release bundles, Python's import system resolves to the installed package, and no sitecustomize or __init__ trap interferes with imports.

## Facts
- Command: /Users/davec/.venv/bin/python3 /tmp/hermes-verify-shadow.py
- Exit code: 0
- yaml resolves to /Users/davec/.venv/lib/python3.13/site-packages/yaml/__init__.py
- No sitecustomize.py trap found in agent directory
- Import yaml succeeds from clean cwd with PYTHONPATH=agent dir
- Shadow yaml files exist in agent apps/desktop/dist and release mac-arm64 bundles
- Agent dir appears in sys.path but does not shadow the installed yaml package

## Concepts
- Python import shadowing
- sitecustomize
- PYTHONPATH
- package resolution

## Files
- `/tmp/hermes-verify-shadow.py`
- `/Users/davec/.venv/lib/python3.13/site-packages/yaml/__init__.py`

_Importance: 4 · Confidence: 1_
