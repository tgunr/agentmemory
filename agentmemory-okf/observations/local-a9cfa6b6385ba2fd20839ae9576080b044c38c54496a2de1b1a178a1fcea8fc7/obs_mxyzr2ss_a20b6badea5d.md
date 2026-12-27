---
type: CommandRun
title: Organized Tommy T music videos into renamed MP3 collection
description: execute_code moved and renamed 27 MP3 files using a manifest
resource: agentmemory://observation/obs_mxyzr2ss_a20b6badea5d
tags: ["file organization", "batch file renaming", "media library management", "commandrun"]
timestamp: 2026-12-22T17:42:07.084905+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python script reorganized a music video collection by reading a manifest from /tmp/tt_manifest.json, moving 27 MP3 files from the source "Tommy T - Videos" directory into a new "Tommy T/Videos" directory, renaming them with zero-padded indices and sanitized titles, copying cover art, then removing the empty source directory.

## Facts
- Source directory: /alpha/media/music/Tommy T - Videos
- Destination directory: /alpha/media/music/Tommy T/Videos
- 27 MP3 files moved, renamed, and organized with zero-padded index prefixes
- Manifest read from /tmp/tt_manifest.json for title mapping
- Cover art copied from /tmp/tt_cover.jpg to cover.jpg in destination
- Source directory removed after successful move (os.rmdir)
- Execution completed successfully with exit_code 0

## Concepts
- file organization
- batch file renaming
- media library management

## Files
- `/alpha/media/music/Tommy T - Videos`
- `/alpha/media/music/Tommy T/Videos`
- `/tmp/tt_manifest.json`
- `/tmp/tt_cover.jpg`

_Importance: 5 · Confidence: 1_
