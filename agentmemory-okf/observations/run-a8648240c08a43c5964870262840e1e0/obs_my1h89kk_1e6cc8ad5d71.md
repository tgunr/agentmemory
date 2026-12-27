---
type: CommandRun
title: SSH log query for Music app sandbox/container activity
description: Ran log show on mini.local filtering Music process logs for access/sandbox/container/bookmark entries
resource: agentmemory://observation/obs_my1h89kk_1e6cc8ad5d71
tags: ["macOS unified logging (log show)", "Music app container and bookmark access", "app sandbox status", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-24T11:26:54.836809+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

Ran a remote macOS unified log query on mini.local to inspect Music app activity related to sandboxing, container access, bookmarks, and permissions over the last 6 hours. The command succeeded and returned log lines showing bookmark resolution, denied Apple account access, an unsandboxed AMS bag data source (sandbox: 0), and the Music container support directory path. This indicates Music was actively accessing container resources and resolving bookmarks without sandbox restrictions.

## Facts
- Executed via SSH to mini.local: log show --last 6h filtered for process == "Music"
- Exit status: ok, no error, duration 6104 ms
- Music process PID 34799 resolved CFURL bookmark data
- Logs show apple account access denied for Music process
- AMS bag network data source reported sandbox: 0 (not sandboxed)
- Container URL: file:///Users/davec/Library/Application%20Support/Music/
- Output filtered to exclude Siri, TCC, keychain, securityd, and JetEngine noise

## Concepts
- macOS unified logging (log show)
- Music app container and bookmark access
- app sandbox status
- SSH remote command execution

## Files
- `/Users/davec/Library/Application%20Support/Music/`

_Importance: 5 · Confidence: 1_
