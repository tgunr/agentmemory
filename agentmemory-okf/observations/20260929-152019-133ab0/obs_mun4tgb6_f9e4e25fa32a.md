---
type: discovery
title: Investigate Python environment and hermes_cli availability
description: Checking sys.path, module location, and runtime command construction
resource: agentmemory://observation/obs_mun4tgb6_f9e4e25fa32a
tags: ["Python sys.path manipulation", "ModuleNotFoundError", "Environment variable isolation", "Bootstrap mechanism", "discovery"]
timestamp: 2026-09-29T20:31:34.862837+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

The user attempted to diagnose why hermes_cli might not be found by checking the Python sys.path and attempting a direct import. The investigation revealed that the hermes runner uses a bootstrap mechanism to inject the agent path into sys.path at runtime, explaining why a standard import fails in the base environment.

## Facts
- Python version is 3.14.7 (darwin-arm64).
- ModuleNotFoundError: No module named 'hermes_cli' when importing directly via python3.
- The runtime command for hermes includes manual sys.path manipulation: sys.path.insert(0, '/Users/davec/.hermes/hermes-agent').
- The hermes runtime strips PYTHONHOME, PYTHONPATH, and VIRTUAL_ENV from the environment.
- PYTHONPATH is currently empty in the inspected process environment.

## Concepts
- Python sys.path manipulation
- ModuleNotFoundError
- Environment variable isolation
- Bootstrap mechanism

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/tools/python-3.14.7+20260901-darwin-arm64/bin/python3`

_Importance: 5 · Confidence: 1_
