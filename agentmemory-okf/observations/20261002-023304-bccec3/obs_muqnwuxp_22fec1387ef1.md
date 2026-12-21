---
type: CommandRun
title: Checked Python and pytest availability
description: Environment check in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muqnwuxp_22fec1387ef1
tags: ["Python virtualenv", "pytest", "PATH resolution", "commandrun"]
timestamp: 2026-10-02T07:49:25.018840+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 2
confidence: 1
---
# Summary

The project has a .venv interpreter, but the default python3 on PATH is a Hermes-managed Python 3.14.7 toolchain without pytest. Tests likely need to be run using the project virtualenv or with pytest installed/available.

## Facts
- .venv/bin/python exists in /Users/davec/Desktop/DXF/imgtagplus-fork.
- The ls command emitted no venv/bin/python path.
- which python3 resolves to /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3.
- python3 -m pytest --version reports "No module named pytest".

## Concepts
- Python virtualenv
- pytest
- PATH resolution

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/.venv/bin/python`
- `/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3`

_Importance: 2 · Confidence: 1_
