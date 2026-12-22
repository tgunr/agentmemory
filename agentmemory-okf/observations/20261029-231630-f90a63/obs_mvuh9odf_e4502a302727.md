---
type: CommandRun
title: Inspect Hermes connections via remote Python script
description: SSH to pro.local executing Python to read connections.json
resource: agentmemory://observation/obs_mvuh9odf_e4502a302727
tags: ["SSH", "JSON configuration", "Hermes connections", "remote execution", "commandrun"]
timestamp: 2026-10-30T04:34:12.767979+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 3
confidence: 1
---
# Summary

A Python script was executed remotely on pro.local to inspect the Hermes application's connections configuration file. The script revealed the active connection state (primary: local, last used: mini) and listed three configured connections, including two SSH targets (mini.local and pve.local) both using user davec.

## Facts
- Executed SSH command on pro.local running inline Python script
- Script reads ~/Library/Application Support/Hermes/connections.json
- Primary connection: local | last used: mini
- Connections listed: local (local, "This device"), mini (ssh, mini.local, davec), pve (ssh, pve.local, davec)
- Exit code 0, no errors

## Concepts
- SSH
- JSON configuration
- Hermes connections
- remote execution

## Files
- `~/Library/Application Support/Hermes/connections.json`

_Importance: 3 · Confidence: 1_
