---
type: FileRead
title: Read kilo-usage plugin.js
description: /Users/davec/.hermes/desktop-plugins/kilo-usage/plugin.js
resource: agentmemory://observation/obs_mu9nzpi0_3d54ee278d33
tags: ["React plugin", "status bar chip", "Electron IPC", "Hermes desktop", "Kilo usage meter", "fileread"]
timestamp: 2026-09-20T10:19:32.949378+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 5
confidence: 1
---
# Summary

Read the kilo-usage plugin source, a Hermes desktop status bar chip that polls a local JSON usage feed every 30s via Electron IPC and displays the active Kilo provider balance. It self-hides for non-Kilo models and is registered as a default-enabled statusBar.right item. No secrets or credentials were present.

## Facts
- React plugin for Hermes desktop status bar that renders a Kilo usage meter chip on the right side (order 110)
- Reads JSON feed from /Users/davec/.hermes/scripts/kilo_usage_status.json every 30 seconds via window.hermesDesktop.readFileText IPC
- Hides itself when the focused model does not start with 'kilo' (e.g., local llamacpp models); unknown model state shows the chip
- Displays provider label and usage display string (e.g., 'Kilo · $36.39 left · Pass $113.51/$68.60'); clicking opens feed.url
- No gateway RPC or API key in the renderer; data flows from cron collector to JSON feed to this chip
- Must pass empty props object {} to jsx(KiloUsageChip) or React production build throws 'Cannot read properties of undefined (reading key)'

## Concepts
- React plugin
- status bar chip
- Electron IPC
- Hermes desktop
- Kilo usage meter

## Files
- `/Users/davec/.hermes/desktop-plugins/kilo-usage/plugin.js`

_Importance: 5 · Confidence: 1_
