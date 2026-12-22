---
type: CommandRun
title: SSH grep on Hermes desktop log for profile/roster entries
description: Ran remotely on pro.local via tail/cut pipeline
resource: agentmemory://observation/obs_mvuh9vy3_09064cef2e7a
tags: ["Hermes Agent SSH forwarding", "control master SSH", "log grep filtering", "commandrun"]
timestamp: 2026-10-30T04:34:22.583487+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 4
confidence: 1
---
# Summary

An SSH command was executed on pro.local to search the Hermes desktop log for profile/roster-related entries. The grep returned only SSH forwarding and control master activity from Hermes Agent v0.22.5 connecting to mini.local, indicating no profile inventory or roster log entries exist in the tail of the log. This matters for understanding Hermes agent session persistence and SSH tunnel management.

## Facts
- Command: ssh pro.local 'grep -a -iE "profile inventory|roster|ssh\]|profiles" ~/.hermes/logs/desktop.log | tail -30 | cut -c1-220'
- Exit code: 0, no error
- Log path: ~/.hermes/logs/desktop.log on remote host
- Hermes Agent v0.22.5 (2026.9.24) · stable · local bf0203a794a0 at /Users/davec/.local/bin/hermes
- SSH control masters opened to davec@mini.local:22 multiple times
- Local port forwarding entries observed (e.g., 127.0.0.1:51796 -> 127.0.0.1:61733)
- Dashboard connections spawned repeatedly between 23:18 and 23:30 on 2026-10-29
- No log lines matched "profile inventory", "roster", or "profiles"; only "[hermes] [ssh]" entries appeared

## Concepts
- Hermes Agent SSH forwarding
- control master SSH
- log grep filtering

## Files
- `~/.hermes/logs/desktop.log`

_Importance: 4 · Confidence: 1_
