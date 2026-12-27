---
type: Search
title: Bang shell command handling in run_inbound.py
description: Search for bang command dispatch references across gateway Python files
resource: agentmemory://observation/obs_mufm9cgh_092d7c2e4480
tags: ["bang shell", "command dispatch", "idle command path", "search"]
timestamp: 2026-09-24T14:17:40.431565+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 5
confidence: 1
---
# Summary

The gateway's inbound runner dispatches "!command" submissions to a local bang shell executor before normal slash command resolution. The handler imports approval/check/run helpers from gateway.bang_shell and returns merged output, with "!!" prefixed messages excluded from this path.

## Facts
- File: /Users/davec/.hermes/hermes-agent/gateway/run_inbound.py
- _hm_dispatch_idle_commands calls _hm_dispatch_bang_shell first before slash command resolution
- _hm_dispatch_bang_shell handles messages starting with "!" (but not "!!") as local shell commands
- Extracts command via text[1:].strip(); empty command sets event.text to USAGE_HINT and returns True
- Imports check_bang_approval, is_bang_command, run_bang_command from gateway.bang_shell
- Search matched 71 total occurrences (truncated at 30)

## Concepts
- bang shell
- command dispatch
- idle command path

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 5 · Confidence: 1_
