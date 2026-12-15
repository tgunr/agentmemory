---
type: file_edit
title: Update macos-integrations documentation
description: Adding Apple Books Library & Audiobooks technical details
resource: agentmemory://observation/obs_mwgfb006_b43b76da7e00
tags: ["macOS file paths", "Apple Books library", "SQLite schema", "Audiobook DRM detection", "ffmpeg probing", "file_edit"]
timestamp: 2026-11-14T13:10:11.137969+00:00
source: agentmemory
session_id: local-3c5638a551616541af36776d3aeea5523a156e6598162a09661369ba607ddaf9
importance: 4
confidence: 1
---
# Summary

The macos-integrations documentation was patched to include detailed technical specifications for the Apple Books library. This includes specific file paths, database schemas, and handling rules for audiobooks and DRM detection.

## Facts
- Books app storage path: `~/Library/Mobile Documents/iCloud~com~apple~iBooks/Documents/`
- Library database location: `.../com.apple.iBooksX/Data/Documents/BKLibrary/BKLibrary-1-*.sqlite`
- SQLite table `ZBKLIBRARYASSET` contains `ZPATH`, `ZCONTENTTYPE`, and `ZFILESIZE`
- Imported audiobooks are stored in `.../com.apple.BKAgentService/.../Audiobooks/sha1-<hash>/`
- Format rules: `.m4b` is supported; `.mp3` imports are silent no-ops
- Audible DRM check: uses a one-minute `ffmpeg` probe to detect `.aax` protection
- Sync behavior: only store purchases sync; imported files do not sync

## Concepts
- macOS file paths
- Apple Books library
- SQLite schema
- Audiobook DRM detection
- ffmpeg probing

## Files
- `references/apple-books-library.md`

_Importance: 4 · Confidence: 1_
