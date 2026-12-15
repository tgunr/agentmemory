---
type: CommandRun
title: Launch and inspect Hermes desktop app
description: Starting Hermes application and checking logs
resource: agentmemory://observation/obs_mxnfwfta_b1f95cbc0a27
tags: ["process management", "SSH tunneling", "log inspection", "Hermes Agent", "commandrun"]
timestamp: 2026-12-14T15:40:56.974809+00:00
source: agentmemory
session_id: local-c42f16385ea7b8aca2700353981a217f7652d0652099c5f194770fe853b8ef3d
importance: 4
confidence: 1
---
# Summary

The command launched the Hermes desktop application, verified its process ID, and retrieved the last 8 lines of the desktop log. The logs indicate a successful connection reuse for the remote dashboard via SSH forwarding.

## Facts
- Hermes application launched via /Applications/Hermes.app
- Process identified as: 33298 /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes
- Remote Hermes Agent version: v0.23.6 (stable)
- SSH forwarding active: 127.0.0.1:61332 -> 127.0.0.1:46751
- Dashboard PID 3117264 is being reused

## Concepts
- process management
- SSH tunneling
- log inspection
- Hermes Agent

## Files
- `~/.hermes/logs/desktop.log`
- `/Applications/Hermes.app`

_Importance: 4 · Confidence: 1_
