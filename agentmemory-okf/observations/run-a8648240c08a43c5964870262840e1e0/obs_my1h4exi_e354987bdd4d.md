---
type: CommandRun
title: SSH log query on mini.local via macOS log show
description: Ran /usr/bin/log show over a 15-second window with process filters
resource: agentmemory://observation/obs_my1h4exi_e354987bdd4d
tags: ["macOS unified logging", "SSH remote execution", "log show command", "process log filtering", "commandrun"]
timestamp: 2026-12-24T11:23:55.158977+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

The terminal tool ran an SSH command on mini.local to query macOS unified logs using /usr/bin/log show for a 15-second window on 2026-12-24. The command suppressed several noisy processes and returned a DaisyDisk cache_delete log entry before truncation. The operation completed successfully in 1663 ms with no errors.

## Facts
- Tool: terminal, command executed via ssh to mini.local running /usr/bin/log show
- Log time range: 2026-12-24 05:11:50 to 2026-12-24 05:12:05, style compact, info level
- Filters excluded SiriRepresentation, MPCExternalPlayback, smarttransitions, coremedia; output capped at 120 lines
- Status ok, duration 1663 ms, no error message
- Sample output shows DaisyDisk[936:2147f87] [com.apple.cache_delete:client] [REDACTED]

## Concepts
- macOS unified logging
- SSH remote execution
- log show command
- process log filtering

_Importance: 4 · Confidence: 1_
