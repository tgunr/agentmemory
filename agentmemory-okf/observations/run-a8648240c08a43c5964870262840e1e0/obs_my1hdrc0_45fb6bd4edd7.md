---
type: CommandRun
title: SSH log query to mini.local failed due to timestamp format
description: terminal tool executing remote macOS log show command
resource: agentmemory://observation/obs_my1hdrc0_45fb6bd4edd7
tags: ["macOS unified logging", "SSH remote command execution", "timestamp format parsing", "commandrun"]
timestamp: 2026-12-24T11:31:11.136712+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

The agent attempted to fetch macOS unified logs from remote host mini.local for a narrow 23-millisecond window, but the timestamp strings lacked the required timezone offset expected by log show. The command returned exit code 0 yet emitted a format conversion failure instead of log entries, so no useful log data was retrieved.

## Facts
- Command ran via ssh to mini.local using /usr/bin/log show
- Requested log window: 2026-12-24 05:11:57.60 to 2026-12-24 05:11:57.80
- Error: Failed conversion of timestamp using format '%Y-%m-%d %H:%M:%S%z'
- Exit code was 0 despite the conversion failure
- Command duration was 743ms; status ok, is_error false
- grep excluded noisy processes including SiriRepresentation, CFNetwork, CoreMedia, launchd, and biome

## Concepts
- macOS unified logging
- SSH remote command execution
- timestamp format parsing

_Importance: 3 · Confidence: 1_
