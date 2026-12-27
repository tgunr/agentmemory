---
type: Search
title: Searched main.js for sandbox/browse/currentDir references
description: post_tool_call hook captured search_files results
resource: agentmemory://observation/obs_muptjghi_46676efbf4da
tags: ["file browser UI", "sandbox mode", "/api/browse endpoint", "current directory path display", "search"]
timestamp: 2026-10-01T17:39:11.282243+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

A search was performed on main.js for patterns related to sandbox, browse, and currentDir. The results reveal a file browsing UI where the frontend delegates folder enumeration to a server-side /api/browse API, displays the current directory path, and shows a sandbox warning when the server reports sandbox mode. Three browse targets are supported: input, output, and viewer.

## Facts
- 24 matches found in /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/static/main.js
- References include browse buttons (input/output/viewer), currentDirPathSpan element, and sandboxWarning element
- browseTarget variable tracks which field ('input', 'output', or 'viewer') the file picker populates
- Folder browsing proxies through /api/browse endpoint because browser cannot enumerate local folders directly
- Server response includes current_path and sandbox boolean to toggle sandbox warning visibility

## Concepts
- file browser UI
- sandbox mode
- /api/browse endpoint
- current directory path display

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/static/main.js`

_Importance: 5 · Confidence: 1_
