---
type: FileRead
title: Read Kilo Usage meter plugin source
description: /Users/davec/.hermes/desktop-plugins/kilo-usage/plugin.js
resource: agentmemory://observation/obs_mu9mnofh_2ac49a2a4e64
tags: ["React plugin", "status bar chip", "file polling", "Electron IPC", "Hermes plugin SDK", "fileread"]
timestamp: 2026-09-20T09:42:12.073375+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Read the kilo-usage plugin.js source, a Hermes desktop status bar chip that polls a local JSON usage feed every 30 seconds and displays the active Kilo provider balance. It hides itself when the focused model is not a Kilo model, avoiding incorrect balance display for other provider families. The plugin uses React with the Hermes plugin SDK and communicates via Electron preview-read IPC with no API keys in the renderer.

## Facts
- File path: /Users/davec/.hermes/desktop-plugins/kilo-usage/plugin.js
- File size: 3174 bytes, 102 lines, not truncated
- Plugin ID: kilo-usage, name: Kilo Usage, defaultEnabled: true
- Renders at statusBar.right with order 110 as kilo-usage-chip
- Reads JSON feed from /Users/davec/.hermes/scripts/kilo_usage_status.json via window.hermesDesktop.readFileText IPC
- Polls every 30 seconds (POLL_MS = 30_000), keeps last cache on read failure
- Hides when focused model does not start with 'kilo' (case-insensitive)
- Displays provider label and balance string, clickable link to feed.url
- Data flow: cron collector → JSON feed → chip; no gateway RPC, no API key in renderer

## Concepts
- React plugin
- status bar chip
- file polling
- Electron IPC
- Hermes plugin SDK

## Files
- `/Users/davec/.hermes/desktop-plugins/kilo-usage/plugin.js`

_Importance: 5 · Confidence: 1_
