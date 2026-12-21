---
type: file_edit
title: Added use_png parameter to image URL builder
description: Modified getViewerImageUrl in main.js to include checkbox state
resource: agentmemory://observation/obs_muwdruuc_8f26be4975a9
tags: ["JavaScript URL query parameters", "DOM checkbox state binding", "image API endpoint", "file_edit"]
timestamp: 2026-10-06T07:52:12.513636+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

A patch edited the getViewerImageUrl function in main.js to append the use_png query parameter based on the checked state of usePngCheck. This ensures the image API receives the PNG preference from the UI checkbox. The edit succeeded with no lint errors.

## Facts
- File modified: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/main.js
- Function changed: getViewerImageUrl(path)
- Added &use_png=${usePngCheck.checked} to the /api/image request URL
- Patch applied successfully with lint status ok

## Concepts
- JavaScript URL query parameters
- DOM checkbox state binding
- image API endpoint

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/main.js`

_Importance: 5 · Confidence: 1_
