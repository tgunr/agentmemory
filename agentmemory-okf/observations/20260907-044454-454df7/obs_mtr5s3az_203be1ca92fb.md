---
type: file_edit
title: Add onPlaylistChange function and call it after playlist selection
description: /private/tmp/apple-all-deploy/index.html
resource: agentmemory://observation/obs_mtr5s3az_203be1ca92fb
tags: ["DOM manipulation", "event handling", "playlist UI", "JavaScript", "file_edit"]
timestamp: 2026-09-07T11:29:53.331633+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 4
confidence: 1
---
# Summary

A patch modified index.html to add an onPlaylistChange() function that shows or hides a "new playlist name" text input depending on whether a playlist is selected in the playlist dropdown, focusing the input when creating a new playlist. The function is invoked right after the selected playlist value is set, ensuring the input visibility reflects the current selection immediately. Linting was skipped for the HTML file.

## Facts
- Patched /private/tmp/apple-all-deploy/index.html (resolved from /tmp/apple-all-deploy/index.html)
- Added onPlaylistChange() function that toggles visibility of #newPlaylistName input based on whether #playlistSelect has a value, focusing the input when a new playlist is selected
- Inserted call to onPlaylistChange() inside the catch block after sel.value = cur, so the UI updates immediately after a playlist is picked
- Lint was skipped because no linter exists for .html files

## Concepts
- DOM manipulation
- event handling
- playlist UI
- JavaScript

## Files
- `/private/tmp/apple-all-deploy/index.html`

_Importance: 4 · Confidence: 1_
