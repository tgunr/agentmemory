---
type: Error
title: Terminal command rejected due to '&' backgrounding
description: Network diagnostics command failed before execution
resource: agentmemory://observation/obs_mxg426ub_0456e9df1ca2
tags: ["terminal command backgrounding", "network diagnostics", "SSH config", "mDNS discovery", "error"]
timestamp: 2026-12-09T12:35:06.659584+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 3
confidence: 1
---
# Summary

A terminal tool call was rejected because the command string ended with '&' to background the dns-sd process. The system prohibits backgrounding in foreground terminal calls and requires using the background=true parameter instead. No command output was produced; the user must re-send the command without '&' and then run follow-up health checks.

## Facts
- Tool name: terminal, task_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5, tool_call_id: call_e63461c3e153894929a86989
- Error: Foreground command uses '&' backgrounding; must re-send without '&' using background=true parameter
- Duration: 7473ms, exit_code: -1, status: error
- Command attempted: ping imacm1.local, dns-sd -B _ssh._tcp local writing to /tmp/mdns.txt, grep ~/.ssh/config for imac/pro.local
- Required fix: Remove trailing '&', use terminal(command="...", background=true) with optional notify_on_complete=true

## Concepts
- terminal command backgrounding
- network diagnostics
- SSH config
- mDNS discovery

## Files
- `/tmp/mdns.txt`
- `~/.ssh/config`

_Importance: 3 · Confidence: 1_
