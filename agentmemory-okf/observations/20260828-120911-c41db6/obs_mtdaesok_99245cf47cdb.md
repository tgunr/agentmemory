---
type: CommandRun
title: Hermes desktop PID and connection config check
description: Verified running Hermes SSH sessions and connections.json pro host entry
resource: agentmemory://observation/obs_mtdaesok_99245cf47cdb
tags: ["process inspection", "SSH tunnel", "Hermes desktop", "connections.json configuration", "commandrun"]
timestamp: 2026-08-28T18:30:44.657936+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

The command inspected running Hermes-related processes and the connections configuration file. It found an active SSH tunnel (PID 44790) but no Electron-based Hermes desktop application binary running. The connections.json reveals a "pro" SSH connection targeting 192.168.88.128 as user davec.

## Facts
- PID 44790 is an active SSH session to 192.168.88.7
- PID 44791 is a bash -c source process
- No Electron MacOS/Hermes binary found running
- connections.json "pro" entry: host 192.168.88.128, user davec, kind ssh, label pro

## Concepts
- process inspection
- SSH tunnel
- Hermes desktop
- connections.json configuration

## Files
- `/Users/davec/Library/Application Support/Hermes/connections.json`

_Importance: 4 · Confidence: 1_
