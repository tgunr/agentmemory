---
type: FileRead
title: Read main.js: model threshold toggle and /api/browse file picker
description: Lines 860-989 of frontend main.js covering model selection UI and server-proxied directory browser
resource: agentmemory://observation/obs_muptsj01_35c894f1d38a
tags: ["file browser dialog", "/api/browse proxy", "sandbox warning", "VLM threshold disabling", "HTML escaping", "model selection UI", "fileread"]
timestamp: 2026-10-01T17:46:14.435016+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

This read inspected the model-selection UI logic and the file browser implementation in the Tailwind-based frontend. It confirms the file picker is server-proxied through /api/browse with sandbox awareness, and that VLM models disable the CLIP-style threshold input. Useful for understanding how the frontend wires model capabilities to UI controls and filesystem browsing.

## Facts
- Model selection handler sets modelWarning.textContent = selected.warning and toggles the 'hidden' class; non-VLM selection hides it.
- When selected.type === "vlm", the threshold input's closest('.grid') group is dimmed (opacity '0.5') and thresholdInput.disabled = true; otherwise opacity '1' and disabled = false.
- openFilePicker(initialPath = "") opens filePickerDialog via openDialog with getBrowseOpener() and then calls loadDirectory(initialPath).
- loadDirectory(path) fetches `/api/browse?path=${encodeURIComponent(path)}`; the browser cannot enumerate local folders, so each step is proxied through the server's constrained filesystem view.
- On non-ok response, dirList shows an error message using escapeHtml(data.detail || 'Unknown error').
- On success it updates currentBrowsePath and currentDirPathSpan.textContent from data.current_path, and toggles sandboxWarning visibility based on data.sandbox.
- Empty folders render "Folder is empty"; items render as buttons with an up-arrow SVG for ".." and a folder SVG otherwise, each calling loadDirectory(item.path) on click; names are escaped with escapeHtml.
- Read was truncated at the catch block around line 928.

## Concepts
- file browser dialog
- /api/browse proxy
- sandbox warning
- VLM threshold disabling
- HTML escaping
- model selection UI

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/static/main.js`

_Importance: 3 · Confidence: 1_
