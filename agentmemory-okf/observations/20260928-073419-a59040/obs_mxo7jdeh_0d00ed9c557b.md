---
type: Error
title: Terminal command execution failed
description: Attempted to run a backgrounded reboot command via terminal tool
resource: agentmemory://observation/obs_mxo7jdeh_0d00ed9c557b
tags: ["shell backgrounding", "asynchronous command execution", "terminal tool constraints", "error"]
timestamp: 2026-12-15T04:34:36.569319+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

The agent attempted to trigger a system reboot using shell backgrounding syntax (&), which is disallowed by the terminal tool. The execution failed with a specific instruction on the correct way to handle asynchronous tasks using tool parameters.

## Facts
- Command attempted: sudo reboot now >/dev/null 2>&1 & echo "reboot requested"
- The tool rejected the use of '&' for backgrounding in a foreground command
- Error suggests using the 'background=true' parameter and 'notify_on_complete=true' instead

## Concepts
- shell backgrounding
- asynchronous command execution
- terminal tool constraints

_Importance: 4 · Confidence: 1_
