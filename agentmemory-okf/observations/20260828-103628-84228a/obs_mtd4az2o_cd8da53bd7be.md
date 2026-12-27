---
type: CommandRun
title: Check Hermes Desktop process and connections.json configs on mini/pro
description: Debugging Hermes Desktop multi-device connection setup via local pgrep and SSH to pro.local
resource: agentmemory://observation/obs_mtd4az2o_cd8da53bd7be
tags: ["Hermes Desktop Electron app", "multi-device connection configuration (connections.json)", "SSH debugging and process inspection (pgrep)", "Electron app process detection", "commandrun"]
timestamp: 2026-08-28T15:39:48.621583+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

A terminal command checked whether Hermes Desktop (an Electron app) was running on mini.local and inspected connections.json configuration files on both mini.local and pro.local over SSH. The process check found no real Hermes/Electron process (only the wrapping ssh command matched the pattern), and the config files exist locally while the remote pro.local config uses version 2 with multiple connections. Output was truncated mid-JSON, so full connection details remain unknown.

## Facts
- pgrep for "Hermes.app/Contents/MacOS/Hermes" and "Electron" returned no actual desktop process matches; the only matches were PID 7174, which was the wrapping ssh command itself (its command line contained the search strings)
- mini.local has two config files: /Users/davec/Library/Application Support/Hermes/connections.json and /Users/davec/Library/Application Support/Hermes/connection.json
- pro.local connections.json (read via ssh -o BatchMode=yes -o ConnectTimeout=8 davec@pro.local) has version 2, primary "local", launchMode "last-used", lastUsed "pve"
- pro.local connections list includes an entry with id "local" and label "This device", plus an entry starting with id "mini" (output truncated before full details)
- SSH commands use ControlPath /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-ssh/4f65357d40288770.sock with ControlMaster/ControlPersist 300 and key ~/.ssh/id_rsa, running as davec@192.168.88.7
- Shell wrapper sources /tmp/hermes-snap-1f55be7f18f9.sh and snapshots environment to /tmp/hermes-snap-1f55be7f18f9.sh.tmp, unset HERMES_SESSION_* etc.

## Concepts
- Hermes Desktop Electron app
- multi-device connection configuration (connections.json)
- SSH debugging and process inspection (pgrep)
- Electron app process detection

## Files
- `/Users/davec/Library/Application Support/Hermes/connections.json`
- `/Users/davec/Library/Application Support/Hermes/connection.json`

_Importance: 4 · Confidence: 1_
