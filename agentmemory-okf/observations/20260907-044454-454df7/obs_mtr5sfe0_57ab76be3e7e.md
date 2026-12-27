---
type: file_edit
title: Add playlist name input fallback in index.html
description: post_tool_call patch on /private/tmp/apple-all-deploy/index.html
resource: agentmemory://observation/obs_mtr5sfe0_57ab76be3e7e
tags: ["DOM element fallback logic", "playlist management", "JavaScript fetch API", "file_edit"]
timestamp: 2026-09-07T11:30:08.988879+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

A patch updated the add-all tracks logic in index.html to check a dropdown select first and fall back to a text input field for the playlist name, trimming whitespace. The API request body now explicitly coerces playlistId to an empty string when no name is provided. This improves robustness when creating or selecting playlists.

## Facts
- Modified /private/tmp/apple-all-deploy/index.html via patch tool
- Added lookup for element with id 'newPlaylistName' as fallback when select has no value
- playlistId payload now uses name || '' to ensure empty string instead of undefined
- Patch applied successfully; lint skipped for .html files

## Concepts
- DOM element fallback logic
- playlist management
- JavaScript fetch API

## Files
- `/private/tmp/apple-all-deploy/index.html`

_Importance: 5 · Confidence: 1_
