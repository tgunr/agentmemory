---
type: CommandRun
title: Checked Tailscale version and service status
description: Ran tailscale version, systemctl is-active tailscaled, and tailscale status commands
resource: agentmemory://observation/obs_mxuaqob9_6412687774cf
tags: ["Tailscale", "VPN client authentication", "systemd service status", "commandrun"]
timestamp: 2026-12-19T10:50:53.205080+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

Executed a terminal command to verify Tailscale installation and connectivity status. The software is installed and the daemon is running, but the user is not authenticated, meaning Tailscale is not currently operational for networking.

## Facts
- Tailscale version 1.106.6 installed with commit 30c547a207dbbdf5bf197462c568a952e7c75c9a
- tailscaled systemd service is active
- Tailscale client is currently logged out
- Command completed successfully with exit code 0

## Concepts
- Tailscale
- VPN client authentication
- systemd service status

## Files
- `/home/davec`

_Importance: 4 · Confidence: 1_
