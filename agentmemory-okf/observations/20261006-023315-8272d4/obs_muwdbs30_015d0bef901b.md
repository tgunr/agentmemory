---
type: FileRead
title: Viewer file loading and job submission logic in main.js
description: Lines 940-1031 of imgtagplus/static/main.js
resource: agentmemory://observation/obs_muwdbs30_015d0bef901b
tags: ["pagination", "viewer state management", "job submission payload", "SSE progress events", "fileread"]
timestamp: 2026-10-06T07:39:42.441461+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 4
confidence: 1
---
# Summary

Read a section of the frontend main.js covering the viewer's paginated image loading (loadViewerFiles) and the startJob submission flow. The viewer fetches /api/images with pagination and handles append vs. fresh loads with state reset and error recovery. startJob assembles the tagging job payload including optional accelerator override.

## Facts
- loadViewerFiles builds URLSearchParams (path, recursive, offset, limit) and fetches /api/images with pagination support
- On non-append load, viewerState is reset (images, total, offset, hasMore, currentPath) and empty/loading state shown
- viewerState.currentPath is updated from data.current_path after fetch; viewerPathInput.value synced
- On error, state is preserved when append is true, otherwise cleared; empty state shown only if no images remain
- startJob validates input path, clears error, resets progress, sets processing state before POST
- Job payload includes input, model_id, threshold, max_tags, recursive, overwrite, and optional accelerator when manualAccelToggle checked
- Accelerator value comes from getEffectiveAccelerator()

## Concepts
- pagination
- viewer state management
- job submission payload
- SSE progress events

## Files
- `imgtagplus/static/main.js`

_Importance: 4 · Confidence: 1_
