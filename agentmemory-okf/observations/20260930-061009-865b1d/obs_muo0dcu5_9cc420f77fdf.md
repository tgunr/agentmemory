---
type: CommandRun
title: brctl status and download timed out after 180s
description: Terminal command execution via post_tool_call hook
resource: agentmemory://observation/obs_muo0dcu5_9cc420f77fdf
tags: ["brctl", "container sync", "command timeout", "commandrun"]
timestamp: 2026-09-30T11:14:51.578328+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

A terminal command combining brctl status, brctl download, and file inspection timed out after 180 seconds. The status output revealed 389 containers with sync disabled because the associated app was uninstalled on 2026-07-13. The download step likely blocked, preventing the subsequent sleep and head commands from executing.

## Facts
- Command: brctl status 2>&1 | head -5; brctl download /Users/davec/Desktop/DXF/project.yml 2>&1; sleep 3; head -5 /Users/davec/Desktop/DXF/project.yml 2>&1
- Exit code 124: command timed out after 180 seconds
- brctl status reported 389 containers matching '*'
- Multiple containers showed SYNC DISABLED (app not installed)
- App uninstalled timestamp: 2026-07-13 13:30:33 +0000
- Target download path: /Users/davec/Desktop/DXF/project.yml

## Concepts
- brctl
- container sync
- command timeout

## Files
- `/Users/davec/Desktop/DXF/project.yml`

_Importance: 4 · Confidence: 1_
