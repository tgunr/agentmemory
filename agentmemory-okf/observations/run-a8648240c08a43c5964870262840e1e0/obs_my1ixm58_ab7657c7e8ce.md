---
type: CommandRun
title: Checked macOS logs for Music sandbox denials
description: SSH query to mini.local for Music process log entries
resource: agentmemory://observation/obs_my1ixm58_ab7657c7e8ce
tags: ["macOS unified logging", "sandbox denial diagnostics", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-24T12:14:37.148901+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

Ran a remote SSH command on mini.local to inspect macOS unified logs for the Music process around 05:11:50-05:15:00. The output contained only the kernel sandbox marker and no matching denial or sandbox log entries. This indicates the log query returned no relevant lines for that time window.

## Facts
- Executed a terminal command over SSH to mini.local.
- Queried /usr/bin/log show for 2026-12-24 05:11:50 through 2026-12-24 05:15:00 with compact info style.
- First grep targeted Music[34799] or Music( and deny/sandbox/not permitted messages, limited to 40 lines.
- Second grep targeted sandbox: Music messages, limited to 20 lines.
- Tool output contained only the marker === kernel sandbox; exit_code was 0 and error_message was null.
- No matching Music denial or kernel sandbox log lines appeared in the returned output.

## Concepts
- macOS unified logging
- sandbox denial diagnostics
- SSH remote command execution

## Files
- `/usr/bin/log`

_Importance: 3 · Confidence: 1_
