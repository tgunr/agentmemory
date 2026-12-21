---
type: CommandRun
title: Check Hermes desktop app and port listeners
description: Diagnostic command on macOS to verify running processes and TCP listeners
resource: agentmemory://observation/obs_mt5imewm_d58d70664b06
tags: ["process inspection", "port listening", "Electron desktop app", "macOS", "lsof", "pgrep", "commandrun"]
timestamp: 2026-08-23T07:58:27.571735+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 3
confidence: 1
---
# Summary

A terminal command verified whether the Hermes Electron desktop app is running and inspected TCP listeners for PIDs 1292, 22207, and 62598. No Electron/Hermes process was found running, though Hermes.app is installed in /Applications. None of the queried PIDs showed as active listeners; the lsof output only listed unrelated system processes.

## Facts
- pgrep found no running Electron/Hermes processes (filters excluded mcp and node_modules)
- Hermes.app exists in /Applications
- lsof -p 1292 (webui) returned no listener for that PID
- lsof -p 22207 returned no listener for that PID
- lsof -p 62598 (gateway) returned no listener for that PID
- Unrelated system listeners found: rapportd (PID 619) on *:49152, ControlCe (PID 646) on *:7000 and *:5000, mediashar (PID 1263) on *:3689, java (PID 1266) on *:4444

## Concepts
- process inspection
- port listening
- Electron desktop app
- macOS
- lsof
- pgrep

## Files
- `/Applications`

_Importance: 3 · Confidence: 1_
