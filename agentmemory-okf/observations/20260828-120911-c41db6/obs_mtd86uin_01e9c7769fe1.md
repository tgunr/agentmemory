---
type: CommandRun
title: Inspect Hermes connections.json and Electron IPC handlers
description: Terminal read of connections.json and grep of main.ts connection bridge registrations
resource: agentmemory://observation/obs_mtd86uin_01e9c7769fe1
tags: ["Electron IPC bridge", "SSH connection registry", "connections.json", "commandrun"]
timestamp: 2026-08-28T17:28:34.556734+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the Hermes connections registry and searched main.ts for connection-related IPC bridge registrations. The registry holds local and SSH connection definitions including plain-text encoded tokens, while main.ts exposes the connection management bridge via ipcMain.handle for list, save, remove, and lifecycle operations. This matters because it reveals how remote SSH connections are configured and exposed to the renderer process.

## Facts
- connections.json at /Users/davec/Library/Application Support/Hermes/connections.json uses version 2 with primary local launch mode
- Registry contains one local connection (This device) and two SSH connections: pve (10.1.2.1, user davec) and pro (pro.local, user davec)
- SSH connection tokens are stored with encoding "plain" (values redacted as secrets)
- No other connections*.json files found under Hermes Application Support directory
- main.ts registers IPC handlers: hermes:connections:list, save, remove, set-primary, set-launch-mode, set-last-used, test, and update-managed at lines 14691-15162

## Concepts
- Electron IPC bridge
- SSH connection registry
- connections.json

## Files
- `/Users/davec/Library/Application Support/Hermes/connections.json`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/main.ts`

_Importance: 5 · Confidence: 1_
