---
type: file_edit
title: Add use_png parameter to file viewer request
description: Updated static/main.js viewer query parameters to include a PNG toggle.
resource: agentmemory://observation/obs_muwdrzxp_c21c5cec27bc
tags: ["JavaScript URLSearchParams", "file viewer pagination", "query parameter", "file_edit"]
timestamp: 2026-10-06T07:52:19.107731+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 4
confidence: 1
---
# Summary

A patch added a use_png query parameter to the file viewer request in static/main.js, sourced from a checkbox state. This extends the request with a PNG-related option while preserving existing path, recursive, offset, and limit values. The edit applied successfully with clean lint output.

## Facts
- Added use_png: viewerUsePngCheck.checked ? 'true' : 'false' to the URLSearchParams object in imgtagplus/static/main.js.
- Existing parameters path, recursive, offset, and limit remain unchanged.
- Patch succeeded and lint status reported ok.

## Concepts
- JavaScript URLSearchParams
- file viewer pagination
- query parameter

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/main.js`

_Importance: 4 · Confidence: 1_
