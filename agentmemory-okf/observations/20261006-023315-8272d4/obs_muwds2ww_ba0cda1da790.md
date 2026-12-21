---
type: FileRead
title: Frontend controller for tagging UI read
description: Read imgtagplus/static/main.js via read_file tool
resource: agentmemory://observation/obs_muwds2ww_ba0cda1da790
tags: ["frontend controller", "single-page application", "DOM manipulation", "XSS prevention", "native dialog elements", "fileread"]
timestamp: 2026-10-06T07:52:22.970848+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 3
confidence: 1
---
# Summary

Read the frontend JavaScript controller for the image tagging single-page application. The file defines DOM references for UI controls, progress tracking, stats display, hardware specs, and native dialogs. It includes an XSS-safe escapeHtml utility and sets up event listeners after DOMContentLoaded.

## Facts
- File path: imgtagplus/static/main.js
- Frontend controller for single-page tagging UI and long-running job state
- Contains escapeHtml function using document.createElement for XSS prevention
- UI element references include model-select, input-path, threshold, max-tags, recursive, use-png, overwrite
- Progress elements include progress-title, progress-file, progress-pct, progress-counts, progress-bar, runtime-clock
- Native dialog elements used: help-dialog, perf-dialog, accel-dialog, file-picker-dialog, lightbox-dialog
- File picker elements include cancel-file-picker, select-dir-btn, dir-list, current-dir-path, sandbox-warning

## Concepts
- frontend controller
- single-page application
- DOM manipulation
- XSS prevention
- native dialog elements

## Files
- `imgtagplus/static/main.js`

_Importance: 3 · Confidence: 1_
