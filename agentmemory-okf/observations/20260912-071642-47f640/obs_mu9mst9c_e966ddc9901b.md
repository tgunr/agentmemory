---
type: file_edit
title: Fixed React JSX missing props in KiloUsageChip render
description: Added empty props object to jsx() call in kilo-usage plugin
resource: agentmemory://observation/obs_mu9mst9c_e966ddc9901b
tags: ["React JSX production mode", "jsx() config.key requirement", "React props object", "file_edit"]
timestamp: 2026-09-20T09:46:11.613247+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Patched the KiloUsageChip status bar component render function to pass an empty props object to React's jsx(), preventing a production error where jsx() attempts to read config.key from undefined. The change includes documentation explaining why props are required.

## Facts
- Modified /Users/davec/.hermes/desktop-plugins/kilo-usage/plugin.js
- Changed render from jsx(KiloUsageChip) to jsx(KiloUsageChip, {})
- Added comment explaining React production jsx() reads config.key and throws without props
- Patch applied successfully, lint status ok

## Concepts
- React JSX production mode
- jsx() config.key requirement
- React props object

## Files
- `/Users/davec/.hermes/desktop-plugins/kilo-usage/plugin.js`

_Importance: 5 · Confidence: 1_
