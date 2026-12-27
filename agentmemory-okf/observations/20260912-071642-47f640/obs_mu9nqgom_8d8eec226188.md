---
type: CommandRun
title: Checked KiloUsageBar processes and disabled launch agent
description: macOS terminal diagnostics for com.davec.kilousagebar
resource: agentmemory://observation/obs_mu9nqgom_8d8eec226188
tags: ["launchd / launchctl agent management", "process inspection with pgrep and ps", "macOS", "commandrun"]
timestamp: 2026-09-20T10:12:21.616207+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

Ran a diagnostic shell command over SSH to identify any processes matching scripts/KiloUsageBar, check whether the launch agent com.davec.kilousagebar is loaded, and persistently disable it via launchctl. The only matching process was the SSH session executing the check itself. The agent is not currently loaded, and the disable command succeeded, ensuring it will not start on future boots.

## Facts
- One matching process found: PID 93668 (ssh, PPID 23430) running a bash -c command containing "scripts/KiloUsageBar" — this is the diagnostic command itself via SSH to davec@192.168.88.7
- launchctl list for com.davec.kilousagebar returned: Could not find service in domain for port (agent not loaded)
- launchctl disable gui/$(id -u)/com.davec.kilousagebar succeeded with output "disabled" (persists across reboot)
- Full output saved to /tmp/kilo_kill6.txt, exit code 0

## Concepts
- launchd / launchctl agent management
- process inspection with pgrep and ps
- macOS

## Files
- `/tmp/kilo_kill6.txt`

_Importance: 4 · Confidence: 1_
