---
type: CommandRun
title: SSH log query for macOS sandbox violations on mini.local
description: Queried system logs via SSH for sandbox deny/violation messages between 05:11:50 and 05:14:30
resource: agentmemory://observation/obs_my1hd4cr_f07bb3bf38c8
tags: ["macOS sandbox", "log show", "SSH remote execution", "sandbox violation", "commandrun"]
timestamp: 2026-12-24T11:30:41.355741+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

A diagnostic SSH command was run on mini.local to inspect macOS system logs for sandbox violations or denials within a three-minute window. The query used log show with compact style and grep filters for deny(, Sandbox:, and violation. No matching log entries were returned, indicating no sandbox violations occurred during that period.

## Facts
- Executed terminal command over SSH on mini.local using /usr/bin/log show
- Log time window: 2026-12-24 05:11:50 to 2026-12-24 05:14:30
- Filtered output for deny(, Sandbox: , and violation patterns
- Command completed with exit code 0 and empty output (no matches found)
- Duration was 3815 ms; task ID run_a8648240c08a43c5964870262840e1e0

## Concepts
- macOS sandbox
- log show
- SSH remote execution
- sandbox violation

_Importance: 3 · Confidence: 1_
