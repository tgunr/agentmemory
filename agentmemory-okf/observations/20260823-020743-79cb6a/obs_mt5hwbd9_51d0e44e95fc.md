---
type: CommandRun
title: Located agent self-update code paths in Hermes CLI
description: Searched ~/.hermes/hermes-agent for update routines and "Update available" references
resource: agentmemory://observation/obs_mt5hwbd9_51d0e44e95fc
tags: ["CLI self-update command", "update_cmd.py", "code search via grep", "commandrun"]
timestamp: 2026-08-23T07:38:09.930819+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 5
confidence: 1
---
# Summary

Ran grep searches in the Hermes agent repository to find where self-update logic lives. Identified update_cmd.py as the update command module, with "Update available" messaging also referenced in _startup_fast.py and main.py. The broader git/pull/install_update search mostly matched installed runtime packages rather than project code.

## Facts
- cli.py and hermes_cli/main.py contain functions matching "def.*update"
- "Update available" string appears in hermes_cli/update_cmd.py, hermes_cli/_startup_fast.py, and hermes_cli/main.py
- Search for def update_agent/def run_update/git pull/def install_update returned mostly runtime library files (pip, shutil), not project source
- The update command routine is located in hermes_cli/update_cmd.py

## Concepts
- CLI self-update command
- update_cmd.py
- code search via grep

## Files
- `cli.py`
- `hermes_cli/main.py`
- `hermes_cli/update_cmd.py`
- `hermes_cli/_startup_fast.py`

_Importance: 5 · Confidence: 1_
