---
type: CommandRun
title: Force-killed wedged turboquant_mlx.serve and restarted via launchctl
description: Terminal command run, auto-approved by smart approval
resource: agentmemory://observation/obs_mta97ioj_ae9b0322befb
tags: ["process management", "force kill / SIGKILL", "launchctl / launchd LaunchAgent", "turboquant_mlx.serve", "commandrun"]
timestamp: 2026-08-26T15:33:46.960323+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

A wedged turboquant_mlx.serve process (PID 47994) did not respond to a standard kill signal and required force termination via pkill -9. The command then attempted to restart the service using its LaunchAgent plist via launchctl load. The operation was auto-approved by smart approval due to the force-kill nature, and the shell command itself was terminated by SIGKILL (exit code -9).

## Facts
- Process 47994 (turboquant_mlx.serve) was wedged and survived a regular kill signal
- Required force termination with pkill -9 -f 'turboquant_mlx.serve'
- Command exited with code -9 (SIGKILL)
- launchctl load issued for /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist
- Command was flagged for force kill and auto-approved by smart approval

## Concepts
- process management
- force kill / SIGKILL
- launchctl / launchd LaunchAgent
- turboquant_mlx.serve

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`

_Importance: 5 · Confidence: 1_
