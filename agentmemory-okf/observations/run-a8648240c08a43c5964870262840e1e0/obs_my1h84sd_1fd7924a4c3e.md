---
type: CommandRun
title: Remote macOS log query for sandbox denials on mini.local
description: SSH log show filtered for deny/sandbox errors, 2026-12-24 05:11:57–05:12:02
resource: agentmemory://observation/obs_my1h84sd_1fd7924a4c3e
tags: ["macOS unified logging", "log show", "sandbox denial filtering", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-24T11:26:48.637405+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

Ran a remote log query over SSH on mini.local to inspect macOS unified logs for sandbox or denial events in a narrow five-second window. The filtered output contained no matching deny or sandbox errors, though it surfaced BiomeAgent file-access calls and a backupd sandbox XPC connection invalid message. This indicates the target time window did not produce the expected sandbox denial signals.

## Facts
- Executed via SSH on mini.local: log show --start "2026-12-24 05:11:57" --end "2026-12-24 05:12:02" --style compact --info
- Grep patterns matched deny|denied|Sandbox|sandbox_ext|not permitted|EACCES|Operation not permitted, excluding SystemUIServer, tccd, DaisyDisk
- No matching sandbox denial errors found in the filtered output
- Output included BiomeAgent file-handle requests for streams/restricted/App.MenuItem/local paths
- backupd reported com.apple.backupd.sandbox.xpc connection invalid
- Command completed in 1876 ms with status ok and no error

## Concepts
- macOS unified logging
- log show
- sandbox denial filtering
- SSH remote command execution

_Importance: 4 · Confidence: 1_
