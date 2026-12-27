---
type: CommandRun
title: Search for update command source in hermes-cli
description: Explored hermes_cli/ directory to locate the update command implementation
resource: agentmemory://observation/obs_mt5hvoph_24c1b25f9794
tags: ["CLI command structure", "git update mechanism", "hermes-cli commands module", "commandrun"]
timestamp: 2026-08-23T07:37:40.560303+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 4
confidence: 1
---
# Summary

The agent searched the hermes-cli codebase to find the source of the update command, expecting a cmd_update.py file containing git pull/checkout logic. The search revealed that cmd_update.py does not exist; instead, commands.py (over 100KB) likely contains the update command implementation, and update-related strings appear in config.py, web_models.py, and bundled frontend assets.

## Facts
- grep found matches for update-related strings in hermes_cli/config.py, hermes_cli/web_models.py, and multiple web_dist asset JS files
- hermes_cli/cmd_update.py does not exist
- hermes_cli/commands.py exists at 106345 bytes, owned by davec, last modified Aug 21 07:19
- No git pull/checkout function references found in cmd_update.py because the file does not exist
- Command ran in /Users/davec/.hermes/hermes-agent with exit code 0

## Concepts
- CLI command structure
- git update mechanism
- hermes-cli commands module

## Files
- `hermes_cli/commands.py`
- `hermes_cli/config.py`
- `hermes_cli/web_models.py`

_Importance: 4 · Confidence: 1_
