---
type: Error
title: TypeError reading 'key' in kilo-usage-chip render
description: Hermes desktop renderer console error from contrib plugin
resource: agentmemory://observation/obs_mu9n0fxb_e91abcfc895b
tags: ["TypeError", "React rendering error", "error boundary", "kilo-usage plugin", "プラグインエラー", "error"]
timestamp: 2026-09-20T09:52:07.578359+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 6
confidence: 1
---
# Summary

A TypeError occurred when rendering the kilo-usage-chip component in the Hermes desktop renderer, caused by accessing 'key' on undefined. The error was caught by an error boundary and propagated through context menu, tooltip, and dropdown UI components. Log lines and plugin metadata were extracted to /tmp/kilo_stack.txt for debugging.

## Facts
- Error: TypeError: Cannot read properties of undefined (reading 'key')
- Component: error-boundary:contrib:kilo-usage:kilo-usage-chip
- Timestamp: 2026-09-20T07:46:34.464Z
- Log source lines: ~/.hermes/logs/desktop.log lines 62728-62775
- Plugin file: ~/.hermes/desktop-plugins/kilo-usage/plugin.js
- App: Hermes desktop mac-arm64 release (app.asar.unpacked)
- Stack trace passes through React render, error boundary, context menu, tooltip, and dropdown components

## Concepts
- TypeError
- React rendering error
- error boundary
- kilo-usage plugin
- プラグインエラー

## Files
- `~/.hermes/logs/desktop.log`
- `~/.hermes/desktop-plugins/kilo-usage/plugin.js`
- `/tmp/kilo_stack.txt`

_Importance: 6 · Confidence: 1_
