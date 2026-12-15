---
type: FileRead
title: Read profile_cwd_sync.sh
description: Inspecting shell initialization script for CWD synchronization
resource: agentmemory://observation/obs_mxnsiw28_516e1c7ead5d
tags: ["shell initialization", "CWD synchronization", "configuration bridge bug", "profile switching", "fileread"]
timestamp: 2026-12-14T21:34:19.856781+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The agent inspected a shell script designed to synchronize the shell's current working directory with the active profile's configuration. This script mitigates a known issue where profile switching in the Desktop GUI results in incorrect directory inheritance due to a bug in web_server.py.

## Facts
- Script path: /Users/davec/.hermes/scripts/profile_cwd_sync.sh
- Purpose: Fixes a bug where subprocesses inherit the wrong TERMINAL_CWD when Desktop GUI profiles switch.
- Mechanism: Uses awk to parse the 'terminal.cwd' key from the profile's config.yaml located in $HERMES_HOME.
- The bug is attributed to config bridge ordering in web_server.py.

## Concepts
- shell initialization
- CWD synchronization
- configuration bridge bug
- profile switching

## Files
- `/Users/davec/.hermes/scripts/profile_cwd_sync.sh`

_Importance: 5 · Confidence: 1_
