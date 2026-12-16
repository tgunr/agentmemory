---
type: Search
title: Search for bang command implementation
description: Locating shell command parsing logic in the gateway
resource: agentmemory://observation/obs_mufmjkl5_72aa26d9b6d8
tags: ["bang shell command", "command parsing", "gateway dispatch", "bang_shell", "search"]
timestamp: 2026-09-24T14:25:37.525943+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 5
confidence: 1
---
# Summary

Searched the codebase for references to bang shell commands to understand how they are parsed and dispatched. Found that the gateway uses bang_shell.py to identify and execute commands starting with '!'.

## Facts
- The core logic for '!' commands is located in gateway/bang_shell.py
- Functions identified: is_bang_command, parse_bang_command, and run_bang_command
- gateway/run_inbound.py handles the dispatch via _hm_dispatch_bang_shell
- Recent commit 41fd05565a added support for ! commands in WebUI/desktop/dashboard

## Concepts
- bang shell command
- command parsing
- gateway dispatch
- bang_shell

## Files
- `gateway/bang_shell.py`
- `gateway/run_inbound.py`

_Importance: 5 · Confidence: 1_
