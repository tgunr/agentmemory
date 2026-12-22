---
type: file_edit
title: Show skipped duplicate count in playlist add success message
description: Updated success notification in /Users/davec/apple-music-add-all/index.html
resource: agentmemory://observation/obs_mtr3xyrm_ab7e05ba970a
tags: ["JavaScript template literals", "Apple Music playlist import", "duplicate handling", "success notification", "file_edit"]
timestamp: 2026-09-07T10:38:28.156736+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 2
confidence: 1
---
# Summary

A small UI edit was made to inform users when songs were skipped as duplicates during a playlist add. The change improves clarity by showing the skipped count only when applicable. This helps explain why the added count may be lower than the number of songs requested.

## Facts
- Patched /Users/davec/apple-music-add-all/index.html around line 297 in the success message after an API response is handled.
- The old success message only reported the number of songs added and the playlist name.
- The new message appends a parenthetical skipped duplicate count when data.skipped is truthy, using singular or plural based on data.skipped === 1.
- The patch returned success true; lint was skipped because no linter exists for .html files.

## Concepts
- JavaScript template literals
- Apple Music playlist import
- duplicate handling
- success notification

## Files
- `/Users/davec/apple-music-add-all/index.html`

_Importance: 2 · Confidence: 1_
