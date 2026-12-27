---
type: CommandRun
title: Inspected Music.app sdef for download command
description: Ran sdef grep to find AppleScript download terminology in Music.app
resource: agentmemory://observation/obs_my240pgq_391f4814ccf2
tags: ["AppleScript sdef", "macOS Music.app automation", "AppleScript commands terminology", "commandrun"]
timestamp: 2026-12-24T22:04:53.354515+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 4
confidence: 1
---
# Summary

Queried Music.app's sdef terminology to locate the download command definition. The output confirms Music.app exposes an AppleScript "download" command (code hookDwnl) for downloading cloud tracks or playlists, requiring read-write library access, which is relevant for building Music.app automation integration.

## Facts
- Command: sdef /System/Applications/Music.app 2>/dev/null | grep -n -A12 'name="download"' | head -40
- Found command name="download" code="hookDwnl" description="download a cloud track or playlist" at line 95
- Download command requires access-group com.apple.Music.library.read-write with rw access
- Direct parameter is type="item": "the shared track, URL track or playlist to download"
- Adjacent commands visible: export (hookExpt) with as/to parameters, fast forward (hookFast)
- Exit code 0, no error, duration 148ms

## Concepts
- AppleScript sdef
- macOS Music.app automation
- AppleScript commands terminology

## Files
- `/System/Applications/Music.app`

_Importance: 4 · Confidence: 1_
