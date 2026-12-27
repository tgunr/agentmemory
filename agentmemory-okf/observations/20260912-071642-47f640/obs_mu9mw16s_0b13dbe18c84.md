---
type: FileRead
title: Kilo usage meter plugin source read
description: /Users/davec/.hermes/desktop-plugins/kilo-usage/plugin.js
resource: agentmemory://observation/obs_mu9mw16s_0b13dbe18c84
tags: ["Hermes desktop plugin", "status bar chip", "usage meter", "React component", "Electron IPC", "fileread"]
timestamp: 2026-09-20T09:48:41.855025+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Read the kilo-usage plugin.js source, a Hermes desktop status bar chip that polls a local JSON usage collector feed every 30s and displays provider-only Kilo balance readout. It hides itself for non-Kilo models and opens a URL on click. This establishes the data flow from cron collector to renderer UI without any API keys or gateway calls in the renderer process.

## Facts
- File is a Hermes desktop status bar plugin that renders a Kilo balance + Pass readout (e.g., "Kilo · $36.39 left · Pass $113.51/$68.60")
- Reads JSON feed at /Users/davec/.hermes/scripts/kilo_usage_status.json written by kilo_usage.py (cron, no_agent, zero LLM tokens)
- Polls every 30 seconds via window.hermesDesktop.readFileText IPC; no gateway RPC, no API key in renderer
- Hides chip when focused model does not start with 'kilo' (e.g., llamacpp); unknown model state shows the chip
- Registered as statusBar.right item with order 110; uses @hermes/plugin-sdk (cn, host, Tip, useValue) and React
- Note: production jsx() requires passing props object even if empty (jsx(KiloUsageChip, {})) to avoid key read error

## Concepts
- Hermes desktop plugin
- status bar chip
- usage meter
- React component
- Electron IPC

## Files
- `/Users/davec/.hermes/desktop-plugins/kilo-usage/plugin.js`

_Importance: 5 · Confidence: 1_
