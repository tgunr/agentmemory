---
type: file_edit
title: Add track selection UI to Singles & EPs page
description: Modified /Users/davec/apple-music-add-all/index.html
resource: agentmemory://observation/obs_mtr4bufl_8e6616304ffc
tags: ["DOM manipulation", "event handlers", "HTML template literals", "file_edit"]
timestamp: 2026-09-07T10:49:15.726163+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

A patch edited index.html to introduce per-track selection instead of adding all songs at once. The UI now defaults all tracks to selected, shows a select-all checkbox, renders individual track rows, and collapses the source album list behind a details/summary element.

## Facts
- Added selectedTracks initialization: flat.map(t => t.id) defaulting all tracks selected
- Replaced "Add all" button (addAll()) with "Add selected" button (addSelected())
- Added select-all checkbox row with id="selAll" and toggleSelectAll() handler
- Added trackList container populated by trackRowsHtml()
- Wrapped album source list in collapsible <details> element

## Concepts
- DOM manipulation
- event handlers
- HTML template literals

## Files
- `/Users/davec/apple-music-add-all/index.html`

_Importance: 5 · Confidence: 1_
