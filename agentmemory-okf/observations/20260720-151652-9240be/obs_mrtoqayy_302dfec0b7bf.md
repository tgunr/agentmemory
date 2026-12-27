---
type: CommandRun
title: Checked launchd status for agentmemory LaunchAgent
description: Terminal command inspecting LaunchAgents plists and launchctl list
resource: agentmemory://observation/obs_mrtoqayy_302dfec0b7bf
tags: ["launchd", "LaunchAgent", "launchctl", "plist", "commandrun"]
timestamp: 2026-07-20T20:36:30.343002+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

A terminal command was run to investigate the launchd configuration and runtime status of the agentmemory LaunchAgent. The command located the plist file at ~/Library/LaunchAgents/com.github.agentmemory.plist, confirmed its stdout/stderr log paths point to /tmp/, and verified via launchctl that the agent is currently active with PID 96877. This matters because it establishes where agentmemory logs live and confirms the service is running.

## Facts
- Found LaunchAgent plists in /Users/davec/Library/LaunchAgents/ including com.github.agentmemory.plist and a .bak copy
- com.github.agentmemory.plist sets StandardOutPath to /tmp/agentmemory.stdout.log and StandardErrorPath to /tmp/agentmemory.stderr.log
- launchctl list shows com.github.agentmemory running with PID 96877
- No agentmemory logs were found in ~/Library/Logs/ directory

## Concepts
- launchd
- LaunchAgent
- launchctl
- plist

## Files
- `/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist`
- `/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist.bak`
- `/tmp/agentmemory.stdout.log`
- `/tmp/agentmemory.stderr.log`

_Importance: 5 · Confidence: 1_
