---
type: CommandRun
title: Debug Python sys.path and module resolution
description: Verifying why 'yaml' is missing initially but found after certain imports
resource: agentmemory://observation/obs_muupxmvf_7ae87658dc21
tags: ["sys.path manipulation", "python module resolution", "virtual environment", "dynamic path modification", "commandrun"]
timestamp: 2026-10-05T03:57:05.160603+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

The user ran a diagnostic script to investigate module availability. The results show that importing 'run_agent' dynamically modifies sys.path, which subsequently allows the 'yaml' module to be discovered from a hermes-managed virtual environment.

## Facts
- Initial sys.path did not include the virtual environment site-packages containing 'yaml'.
- Importing 'run_agent' successfully adds '/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/19ec23bd331c4f55a444aa2ba4fad79b/venv/lib/python3.14/site-packages' to sys.path.
- The 'yaml' module is located within a specific hermes environment venv.

## Concepts
- sys.path manipulation
- python module resolution
- virtual environment
- dynamic path modification

## Files
- `/tmp/hermes-verify-why.py`

_Importance: 5 · Confidence: 1_
