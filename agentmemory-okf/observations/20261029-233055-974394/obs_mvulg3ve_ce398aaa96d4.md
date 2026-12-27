---
type: CommandRun
title: Checked build tooling availability on pro.local desktop app
description: Remote SSH inspection of node_modules/.bin for vite, electron-builder, and tsc
resource: agentmemory://observation/obs_mvulg3ve_ce398aaa96d4
tags: ["electron-builder", "vite", "vitest", "node_modules/.bin", "SSH remote command execution", "commandrun"]
timestamp: 2026-10-30T06:31:11.254697+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 2
confidence: 1
---
# Summary

A remote SSH check on pro.local inspected installed dev binaries for the desktop app and its parent package. It confirmed electron-builder, vite, and vitest are present in the desktop app's node_modules/.bin, while tsc and parent-level electron-builder/vite were absent. This matters for determining which build/test tooling to use locally versus remotely.

## Facts
- Command executed over SSH to host pro.local, working directory ~/.hermes/hermes-agent/apps/desktop
- Counted entries in apps/desktop/node_modules/.bin (wc -l output showed 1 line)
- grep found electron-builder, vite, and vitest available in apps/desktop/node_modules/.bin
- No tsc binary was listed
- Checked ~/.hermes/hermes-agent/node_modules/.bin for electron-builder/vite; no matches returned
- Command exit code 0

## Concepts
- electron-builder
- vite
- vitest
- node_modules/.bin
- SSH remote command execution

## Files
- `~/.hermes/hermes-agent/apps/desktop`
- `~/.hermes/hermes-agent`

_Importance: 2 · Confidence: 1_
