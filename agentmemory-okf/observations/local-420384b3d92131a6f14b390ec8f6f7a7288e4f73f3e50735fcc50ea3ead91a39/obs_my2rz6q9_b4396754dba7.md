---
type: CommandRun
title: Verified agent memory tunnel service and port 3111 listener
description: Terminal status check on macOS workdir /Users/davec
resource: agentmemory://observation/obs_my2rz6q9_b4396754dba7
tags: ["launchd", "SSH tunnel", "port 3111", "agent memory service", "commandrun"]
timestamp: 2026-12-25T09:15:33.201721+00:00
source: agentmemory
session_id: local-420384b3d92131a6f14b390ec8f6f7a7288e4f73f3e50735fcc50ea3ead91a39
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to check the status of the agent memory tunnel on a macOS system. The launchd service com.davec.agentmemory-tunnel is active under PID 12326, and SSH is listening on localhost:wsynch (port 3111), confirming the tunnel is operational. The referenced store path does not exist, indicating it has been moved to PVE as the path name suggests.

## Facts
- launchd service com.davec.agentmemory-tunnel is running with PID 12326
- Port 3111 (localhost:wsynch) is being listened on by SSH process PID 12326
- Store path /nonexistent-agentmemory-store-moved-to-pve does not exist
- Command completed with exit code 0 in 487ms

## Concepts
- launchd
- SSH tunnel
- port 3111
- agent memory service

## Files
- `/nonexistent-agentmemory-store-moved-to-pve`

_Importance: 4 · Confidence: 1_
