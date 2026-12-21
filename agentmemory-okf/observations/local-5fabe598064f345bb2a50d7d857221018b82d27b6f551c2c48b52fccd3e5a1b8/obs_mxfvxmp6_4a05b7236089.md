---
type: CommandRun
title: Hermes disk usage check interrupted
description: Terminal command analyzing ~/.hermes/ storage exited with code 130
resource: agentmemory://observation/obs_mxfvxmp6_4a05b7236089
tags: ["disk usage analysis", "directory size inspection", "~/.hermes/", "commandrun"]
timestamp: 2026-12-09T08:47:37.002425+00:00
source: agentmemory
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to inspect disk usage under ~/.hermes/ and list large log files, but it was interrupted after ~31 seconds with exit code 130. Before interruption, it revealed that installs (6.2G), profiles (5.5G), and sessions (5.2G) dominate storage, alongside a 1.0G state.db and several log files up to 12M.

## Facts
- Tool: terminal; command: du -sh ~/.hermes/* | sort -h | tail -15, followed by log file listings
- Exit code: 130 (SIGINT/interrupted); status: error; is_error: true
- Duration: 31491 ms
- Largest items: installs 6.2G, profiles 5.5G, sessions 5.2G, hermes-agent 4.2G, tools 2.1G, state.db 1.0G
- Log files: agentmemory_observer_debug.log 12M, webui.log 410K, gateway-starts.log 718B, interrupt_debug.log 1.9K
- Output truncated with "[Command interrupted]"

## Concepts
- disk usage analysis
- directory size inspection
- ~/.hermes/

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/installs`
- `/Users/davec/.hermes/profiles`
- `/Users/davec/.hermes/sessions`
- `/Users/davec/.hermes/agentmemory_observer_debug.log`
- `/Users/davec/.hermes/webui.log`

_Importance: 5 · Confidence: 1_
