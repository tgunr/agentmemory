---
type: CommandRun
title: Terminal check: LaunchAgents, agentmemory processes, and SSH to pve.local
description: Cron task cron:9dfd463ca7d0:3e77c188115248fe991b5400580fdbf6
resource: agentmemory://observation/obs_my2s0cdp_cab00b615c9e
tags: ["LaunchAgents", "agentmemory tunnel", "SSH BatchMode", "com.github.agentmemory.plist", "commandrun"]
timestamp: 2026-12-25T09:16:27.181069+00:00
source: agentmemory
session_id: local-420384b3d92131a6f14b390ec8f6f7a7288e4f73f3e50735fcc50ea3ead91a39
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the system state for agentmemory: checked LaunchAgents for tunnel plists, read plist content (not found on mini), listed running agentmemory processes, and verified passwordless SSH access to pve.local as both davec and root. The command succeeded with all SSH checks passing and several agentmemory node processes active.

## Facts
- Tool: terminal, duration 1243ms, exit_code 0, status ok
- LaunchAgents directory contains com.davec.agentmemory-tunnel.plist and disabled com.github.agentmemory.plist.disabled-20261219T013907
- com.github.agentmemory.plist not found on mini
- Running processes include two node /Volumes/AI/agentmemory/dist/standalone.mjs instances and multiple agentmemory-mcp processes
- SSH to pve.local works with BatchMode=yes for both davec (davec-ok) and root (root-ok)

## Concepts
- LaunchAgents
- agentmemory tunnel
- SSH BatchMode
- com.github.agentmemory.plist

## Files
- `~/Library/LaunchAgents/com.davec.agentmemory-tunnel.plist`
- `~/Library/LaunchAgents/com.github.agentmemory.plist.disabled-20261219T013907`
- `/Volumes/AI/agentmemory/dist/standalone.mjs`
- `/opt/homebrew/bin/agentmemory-mcp`

_Importance: 5 · Confidence: 1_
