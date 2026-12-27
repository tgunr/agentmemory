---
type: CommandRun
title: Stop turboquant MLX server and disable launchd job
description: macOS: unload com.turboquant.serve.plist, free port 8000, park plist with timestamp
resource: agentmemory://observation/obs_mupxhkac_fb72f73efa8d
tags: ["launchd", "launchctl unload", "macOS LaunchAgents", "turboquant_mlx", "port 8000", "process cleanup", "commandrun"]
timestamp: 2026-10-01T19:29:41.361349+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

The turboquant MLX server was stopped by unloading its launchd job and verifying no processes or port bindings remained on 8000. The launchd plist was renamed to a timestamped disabled file to keep it from re-launching. This is a routine service shutdown/cleanup operation.

## Facts
- Ran `launchctl unload -w /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`; `launchctl list | grep -i turboquant` returned no job (service unloaded).
- `ps -eo pid,command | grep turboquant_mlx` found no lingering processes.
- Force-killed any process listening on TCP port 8000 via `lsof -nP -iTCP:8000 -sTCP:LISTEN -t`; port 8000 confirmed free afterward.
- Moved the plist to /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist.disabled-20261001; prior disabled file com.turboquant.serve.plist.disabled-20260827 also exists.
- Command exit code 0, no errors reported.

## Concepts
- launchd
- launchctl unload
- macOS LaunchAgents
- turboquant_mlx
- port 8000
- process cleanup

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist.disabled-20261001`

_Importance: 5 · Confidence: 1_
