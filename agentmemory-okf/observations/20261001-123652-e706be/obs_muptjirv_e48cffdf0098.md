---
type: FileRead
title: Read main.js directory browsing and model threshold UI logic
description: imgtagplus static frontend JavaScript
resource: agentmemory://observation/obs_muptjirv_e48cffdf0098
tags: ["file picker dialog", "server-side filesystem browsing via /api/browse", "VLM threshold input disabling", "JavaScript DOM manipulation", "fileread"]
timestamp: 2026-10-01T17:39:14.234988+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 2
confidence: 1
---
# Summary

The agent read a section of the imgtagplus frontend main.js covering model warning and threshold UI logic plus directory browsing. The code shows that VLM models disable and dim the threshold input, while the file picker proxies folder enumeration through /api/browse since browsers cannot directly enumerate local folders. This reveals the frontend relies on a constrained server-side filesystem view for file selection.

## Facts
- File read: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/static/main.js, offset 860, limit 130 lines
- Lines 866-874 toggle threshold input opacity and disabled state based on whether selected model type is "vlm"
- Lines 877-881 define openFilePicker which uses getBrowseOpener and loadDirectory
- Lines 883-929 define async loadDirectory(path) fetching /api/browse?path= to enumerate server-side filesystem via dialog proxy
- loadDirectory renders folder items as buttons in dirList, with special handling for ".." parent and file icons
- Sandbox warning visibility is controlled by data.sandbox from the browse API response

## Concepts
- file picker dialog
- server-side filesystem browsing via /api/browse
- VLM threshold input disabling
- JavaScript DOM manipulation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/static/main.js`

_Importance: 2 · Confidence: 1_
