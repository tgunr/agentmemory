---
type: CommandRun
title: Debug iMCP and keep-alive launchd status
description: Investigating process death and launchd restart behavior
resource: agentmemory://observation/obs_mt2xs5sm_80e440c3cea9
tags: ["launchd", "process monitoring", "keep-alive wrapper", "macOS service management", "commandrun"]
timestamp: 2026-08-21T12:39:31.410838+00:00
source: agentmemory
session_id: 20260821_073525_f61b2b
importance: 5
confidence: 1
---
# Summary

The agent executed a diagnostic script to check if launchd successfully restarted the iMCP keep-alive wrapper. Results indicate that while the main iMCP process is running, the keep-alive service has not restarted as expected and the process is running independently.

## Facts
- launchctl list shows iMCP service (48750) is running with PPID 0
- launchctl list shows keepalive service (48747) with PPID -15
- iMCP is running standalone under PID 48750, not under the expected keep-alive wrapper
- The specific keep-alive process (1288) remained dead after a 15s wait

## Concepts
- launchd
- process monitoring
- keep-alive wrapper
- macOS service management

## Files
- `/Applications/iMCP.app/Contents/MacOS/iMCP`

_Importance: 5 · Confidence: 1_
