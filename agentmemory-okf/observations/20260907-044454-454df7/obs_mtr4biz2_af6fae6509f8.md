---
type: file_edit
title: Refactor track list rendering to support per-song selection
description: index.html patch adding trackRowsHtml, selection state, and toggle handlers
resource: agentmemory://observation/obs_mtr4biz2_af6fae6509f8
tags: ["JavaScript DOM manipulation", "checkbox selection state", "select-all pattern", "track list rendering", "inline event handlers", "file_edit"]
timestamp: 2026-09-07T10:49:00.874498+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

A patch modified index.html to replace the simple "Add all to playlist" track list with a per-song selection UI. renderTrackList now stores tracks in currentTracks, defaults selectedTracks to all IDs, renders a select-all row and per-row checkboxes via trackRowsHtml, and wires up onToggle/updateSelAll/toggleSelectAll handlers. The action button changed from addAll() to addSelected().

## Facts
- Path: /Users/davec/apple-music-add-all/index.html
- Added functions: trackRowsHtml, onToggle, updateSelAll, toggleSelectAll
- renderTrackList now sets currentTracks and selectedTracks (default all selected)
- Button changed from addAll() to addSelected()
- Added select-all row with selAll checkbox and per-row checkboxes via trackRowsHtml
- Patch applied successfully; lint skipped because no linter for .html files

## Concepts
- JavaScript DOM manipulation
- checkbox selection state
- select-all pattern
- track list rendering
- inline event handlers

## Files
- `/Users/davec/apple-music-add-all/index.html`

_Importance: 5 · Confidence: 1_
