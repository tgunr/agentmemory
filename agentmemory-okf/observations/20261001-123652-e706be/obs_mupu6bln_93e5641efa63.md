---
type: Search
title: Sandbox references found in static assets
description: search_files for sandbox|Sandbox|SANDBOX in /imgtagplus/static
resource: agentmemory://observation/obs_mupu6bln_93e5641efa63
tags: ["sandbox warning UI", "DOM element visibility toggling", "search"]
timestamp: 2026-10-01T17:56:58.042169+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

A content search for sandbox-related terms in the static directory found 6 matches across main.js and index.html. The JavaScript references a sandboxWarning element and toggles its visibility based on a data.sandbox flag, while the HTML defines the warning element and its explanatory text about restricted workspace sandbox directory access.

## Facts
- main.js line 69: const sandboxWarning = document.getElementById('sandbox-warning');
- main.js lines 899-902: conditional logic showing/hiding sandboxWarning based on data.sandbox
- index.html line 553: element with id="sandbox-warning"
- index.html line 560: text "Sandbox Mode: Access is restricted to the workspace sandbox directory."
- Total 6 matches across 2 files: main.js (4 matches) and index.html (2 matches)

## Concepts
- sandbox warning UI
- DOM element visibility toggling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/static/main.js`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/static/index.html`

_Importance: 3 · Confidence: 1_
