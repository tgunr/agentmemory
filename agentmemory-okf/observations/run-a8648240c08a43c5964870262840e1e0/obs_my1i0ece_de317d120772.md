---
type: discovery
title: Explored Music playback session archives on mini.local
description: Remote SSH diagnostic scanning Music library archives and preferences for download-related data
resource: agentmemory://observation/obs_my1i0ece_de317d120772
tags: ["macOS Music app", "playback session archive", "opackCoder compression", "protobuf", "plutil preference inspection", "SSH remote execution", "discovery"]
timestamp: 2026-12-24T11:48:47.390315+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

A remote diagnostic on mini.local searched the Music app's PlaybackSessions directory and inspected the Music preferences plist for download-related keys. The find output reveals many per-item playback session archives, each with compressed metadata, content-item protobuf, behavior data, and an Info.plist. Truncation hid the preference grep results, so download/redownload behavior remains unresolved.

## Facts
- SSH command to mini.local ran find over /Users/davec/Library/Application Support/Music and used plutil to grep ~/Library/Preferences/com.apple.Music.plist for download, redownload, and error keys.
- Found playback session archives under /Users/davec/Library/Application Support/Music/PlaybackSessions/ including IDs IT-288946, IT-452514, IT-288048, IT-290739, IT-285961, IT-286030, IT-369272, and IT-290636; output was truncated after IT-290636.
- Each playback session archive contains metadata.opackCoder.gz, contentItem.protobuf.gz, behavior.opackCoder.gz, and Info.plist.
- The plutil grep results for download/redownload/error were not visible due to truncation; the command completed successfully in 867 ms with no error.

## Concepts
- macOS Music app
- playback session archive
- opackCoder compression
- protobuf
- plutil preference inspection
- SSH remote execution

## Files
- `/Users/davec/Library/Application Support/Music/PlaybackSessions`
- `/Users/davec/Library/Preferences/com.apple.Music.plist`

_Importance: 4 · Confidence: 1_
