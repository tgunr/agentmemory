---
type: Error
title: Terminal command timeout
description: Execution of 'ps aux | head -3' failed due to timeout
resource: agentmemory://observation/obs_mxo7fr7k_2f739f9eb33f
tags: ["command timeout", "process monitoring", "exit code 124", "error"]
timestamp: 2026-12-15T04:31:47.840388+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 2
confidence: 1
---
# Summary

The attempt to inspect running processes via 'ps aux' timed out because the 15-second limit was exceeded. The system suggests increasing the timeout or running the command in the background.

## Facts
- Command: ps aux | head -3
- Timeout set to 15 seconds
- Exit code: 124 (timeout reached)

## Concepts
- command timeout
- process monitoring
- exit code 124

_Importance: 2 · Confidence: 1_
