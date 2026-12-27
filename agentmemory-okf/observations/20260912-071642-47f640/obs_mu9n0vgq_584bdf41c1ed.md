---
type: FileRead
title: Read kilo-usage plugin.js lines 85-102
description: Hermes desktop plugin file at /Users/davec/.hermes/desktop-plugins/kilo-usage/plugin.js
resource: agentmemory://observation/obs_mu9n0vgq_584bdf41c1ed
tags: ["React JSX props requirement", "desktop plugin status bar registration", "kilo-usage plugin", "fileread"]
timestamp: 2026-09-20T09:52:27.716780+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

Read the end of the kilo-usage plugin.js file, revealing it registers a status bar right chip component for displaying Kilo balance and Pass usage. The file includes an important comment about always passing a props object to jsx() in React production builds. The read was truncated and requires offset=103 to see the final three lines.

## Facts
- File path: /Users/davec/.hermes/desktop-plugins/kilo-usage/plugin.js
- File size: 3405 bytes, total 105 lines, read was truncated showing lines 85-102
- Plugin exports default object with id 'kilo-usage', name 'Kilo Usage', defaultEnabled true
- register(ctx) registers component 'kilo-usage-chip' in area 'statusBar.right' with order 110
- Comment notes React production jsx() requires props object to avoid "Cannot read properties of undefined (reading 'key')"
- Hint suggests continuing read at offset=103 for remaining lines 103-105

## Concepts
- React JSX props requirement
- desktop plugin status bar registration
- kilo-usage plugin

## Files
- `/Users/davec/.hermes/desktop-plugins/kilo-usage/plugin.js`

_Importance: 4 · Confidence: 1_
