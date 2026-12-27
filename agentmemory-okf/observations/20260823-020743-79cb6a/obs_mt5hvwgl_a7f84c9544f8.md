---
type: Search
title: Update command definition located in Hermes CLI commands module
description: search_files result for update command in commands.py
resource: agentmemory://observation/obs_mt5hvwgl_a7f84c9544f8
tags: ["CLI command registry", "Hermes Agent", "update command", "命令定义", "search"]
timestamp: 2026-08-23T07:37:50.608918+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 4
confidence: 1
---
# Summary

The search_files tool located the update command definition and its references in the Hermes CLI commands module, showing how the update command is registered as a CLI command with busy_policy dispatch and where it appears in command lists and Slack-only command sets.

## Facts
- CommandDef("update", "Update Hermes Agent to the latest version", "Info", busy_policy="dispatch") defined at lines 384-385
- "update" appears in command list at line 725
- "update" is included in _SLACK_VIA_HERMES_ONLY frozenset at line 1369
- Search found 15 total matches across the codebase

## Concepts
- CLI command registry
- Hermes Agent
- update command
- 命令定义

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 4 · Confidence: 1_
