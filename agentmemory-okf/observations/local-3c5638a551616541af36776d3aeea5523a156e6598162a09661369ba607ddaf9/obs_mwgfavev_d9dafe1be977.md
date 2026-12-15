---
type: file_write
title: Create Apple Books integration reference
description: Documentation for macOS Apple Books library structure and audiobook handling
resource: agentmemory://observation/obs_mwgfavev_d9dafe1be977
tags: ["macOS file system", "SQLite database schema", "Audiobook conversion", "DRM detection", "ffmpeg/ffprobe", "Apple Books (iBooksX)", "file_write"]
timestamp: 2026-11-14T13:10:05.175943+00:00
source: agentmemory
session_id: local-3c5638a551616541af36776d3aeea5523a156e6598162a09661369ba607ddaf9
importance: 5
confidence: 1
---
# Summary

Created a comprehensive technical reference for interacting with the Apple Books library on macOS. This includes database schema details, file system locations, and protocols for handling audiobook conversions and DRM detection.

## Facts
- Library database path: ~/Library/Containers/com.apple.iBooksX/Data/Documents/BKLibrary/BKLibrary-1-*.sqlite
- iCloud Drive path: ~/Library/Mobile Documents/iCloud~com~apple~iBooks/Documents/
- Imported audiobooks are stored in ~/Library/Containers/com.apple.BKAgentService/Data/Documents/iBooks/Books/Audiobooks/
- SQLite table ZBKLIBRARYASSET is the source of truth for assets
- Apple Books does not support .mp3 imports; files must be converted to .m4b first
- Audible .aax files require probing via ffprobe/ffmpeg to detect FairPlay DRM before attempting conversion

## Concepts
- macOS file system
- SQLite database schema
- Audiobook conversion
- DRM detection
- ffmpeg/ffprobe
- Apple Books (iBooksX)

## Files
- `references/apple-books-library.md`

_Importance: 5 · Confidence: 1_
