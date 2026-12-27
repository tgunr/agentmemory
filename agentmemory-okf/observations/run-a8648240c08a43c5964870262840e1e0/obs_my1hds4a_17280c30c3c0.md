---
type: CommandRun
title: Inspect Apple Music library structure via SSH
description: SSH to mini.local listing Music directories and extended attributes
resource: agentmemory://observation/obs_my1hds4a_17280c30c3c0
tags: ["SSH", "macOS extended attributes", "Apple Music library", "directory listing", "com.apple.quarantine", "commandrun"]
timestamp: 2026-12-24T11:31:12.154977+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

A terminal command was run over SSH to mini.local to inspect the Apple Music library directory structure, extended attributes, and related application support folders. The output reveals the media library under davec's home directory, including a Tori Amos album, quarantine attributes on several directories, and the presence of PlaybackSessions in Application Support. This provides context for media file organization and potential sandboxing considerations.

## Facts
- Command executed via SSH on mini.local as user davec
- Music library located at /Users/davec/Music/Music/Media.localized
- Contains Amos, Tori directory with subfolder "to venus and back - venus orbiting"
- Directories have com.apple.quarantine extended attribute set
- ~/Library/Application Support/Music contains PlaybackSessions directory
- ~/Library/Containers directory exists with multiple container folders
- Command completed successfully with exit code 0

## Concepts
- SSH
- macOS extended attributes
- Apple Music library
- directory listing
- com.apple.quarantine

## Files
- `/Users/davec/Music/Music/Media.localized`
- `/Users/davec/Library/Application Support/Music`
- `/Users/davec/Library/Containers`

_Importance: 3 · Confidence: 1_
