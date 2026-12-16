---
type: discovery
title: Search results for process_manage tool
description: Identifying terminal process management capabilities
resource: agentmemory://observation/obs_mw7ympg1_20364a5e61b1
tags: ["terminal process management", "session_id", "asynchronous process polling", "desktop commander", "discovery"]
timestamp: 2026-11-08T15:01:14.446122+00:00
source: agentmemory
session_id: local-eb3262a9ff1b2c70c213150e480926fffcbce7105253a8814a297745e4e25791
importance: 5
confidence: 1
---
# Summary

The search identified the 'process_manage' tool and its associated workflow for managing long-running terminal processes. This provides the mechanism for interacting with background processes via session IDs and specific actions like poll, write, and submit.

## Facts
- The 'process_manage' tool allows polling, waiting on, sending input to, or killing terminal processes.
- Completed results are retrievable by session_id for up to 7 days (max 64 results per profile).
- 'poll' action returns status and new output; 'write' sends raw bytes, while 'submit' appends a newline.
- 'mcp__desktop_commander__start_process' is used to initiate terminal processes on macOS via /bin/zsh.

## Concepts
- terminal process management
- session_id
- asynchronous process polling
- desktop commander

_Importance: 5 · Confidence: 1_
