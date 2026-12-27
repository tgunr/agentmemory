---
type: Search
title: Viewer and processing checkbox/function references in index.html and main.js
description: Grep for recursive/overwrite/checkbox/viewer- tokens and function definitions
resource: agentmemory://observation/obs_muwddk8n_ac606d9f3557
tags: ["viewer recursive toggle", "UI state management", "main.js functions", "search"]
timestamp: 2026-10-06T07:41:05.587659+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 4
confidence: 1
---
# Summary

A grep across index.html and main.js located the UI controls for recursive scanning, overwrite, and the viewer section, plus the main.js functions governing viewer behavior and runtime/accelerator UI. This confirms the viewer recursive toggle is wired into summary and loading state logic.

## Facts
- index.html defines checkboxes: show-output-dir, recursive, overwrite, viewer-recursive, dark-mode-toggle, manual-accelerator
- Viewer section (#viewer-view) has path input, browse/use-source/load buttons, recursive toggle, summary, error message, grid/list mode toggles, count badge, empty state, results grid, and load-more footer
- main.js references viewerRecursiveCheck element and uses it in renderViewerSummary and setViewerLoading
- renderViewerSummary labels scope as 'including subdirectories' when viewerRecursiveCheck.checked else 'in this directory'
- setViewerLoading disables viewerRecursiveCheck while loading
- main.js contains escapeHtml, updateSliderProgress, getSelectedAccelerator, formatRuntime, renderRuntime, stopRuntimeTimer, startRuntimeTimer, syncRuntimeFromStatus, resetProgressForNewRun, setSelectedAccelerator, getEffectiveAccelerator, syncAcceleratorUI, updateViewToggle, setActiveView, getBrowseOpener, getViewerImageUrl, setViewerError, setViewerEmptyState, renderViewerSummary, setViewerLoading, and more

## Concepts
- viewer recursive toggle
- UI state management
- main.js functions

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/index.html`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/main.js`

_Importance: 4 · Confidence: 1_
