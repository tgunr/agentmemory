---
type: Search
title: Grep main.js for API, recursive, checkbox, options references
description: Inspection of client-side image/tag/recursive handling in imgtagplus
resource: agentmemory://observation/obs_muwdblyo_bd2156172c55
tags: ["recursive browsing", "image API", "tag API", "dialog helpers", "search"]
timestamp: 2026-10-06T07:39:34.509807+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 3
confidence: 1
---
# Summary

A grep of main.js surfaced how recursive browsing, image/tag API calls, dialog helpers, and accelerator options are wired together. The client mirrors recursive state between the main and viewer checkboxes and passes it to both /api/images and /api/tag requests.

## Facts
- File inspected: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/main.js
- Line 294: imageUrl helper returns /api/image?path=encodeURIComponent(path)
- Line 370: UI message mentions enabling recursive browsing for subdirectories
- Line 510: Manual Accelerator options setup based on system capabilities
- Lines 677/715: openDialog and wireDialog helpers accept options objects
- Line 829: viewerRecursiveCheck.checked mirrors recursiveCheck.checked
- Line 963: recursive param sent when fetching /api/images
- Line 967: fetch to /api/images with query params
- Line 1023: recursiveCheck.checked included in tag request
- Line 1036: fetch to /api/tag
- Line 1071: recursiveCheck.disabled toggled during processing
- No matches for localStorage in main.js

## Concepts
- recursive browsing
- image API
- tag API
- dialog helpers

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/main.js`

_Importance: 3 · Confidence: 1_
