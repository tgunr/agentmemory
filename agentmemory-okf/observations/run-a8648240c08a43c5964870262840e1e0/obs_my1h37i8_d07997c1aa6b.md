---
type: CommandRun
title: SSH log query for Music process errors on mini.local
description: Ran log show via SSH targeting Music app process with error/connection filters
resource: agentmemory://observation/obs_my1h37i8_d07997c1aa6b
tags: ["macOS unified logging", "MusicKit", "CFNetwork", "AirPlay / external playback", "SSH log diagnostics", "commandrun"]
timestamp: 2026-12-24T11:22:58.880158+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

An SSH command queried macOS unified logs on mini.local for the Music process, filtering for connection and error-related messages over the past 90 minutes. The command succeeded and returned playback, MusicKit catalog database, external playback (AirPlay), and CFNetwork diagnostic entries showing normal operation with no errors.

## Facts
- Command executed on mini.local via SSH with 6187ms duration, status ok
- Targeted macOS unified logs for process "Music" over last 90 minutes
- Filters included AMConnection, download, cocoa, NSError, errno, denied, permission, -54, 54; excluded SiriRepresentation
- Music process PID 34799 logged catalog database writes to ~/Music/Music/Music Library.musiclibrary/com.apple.MusicKit/downloaded_catalog_data/MusicCatalogData.db
- Logs show external playback configuration denying AirPlay, using audio-only mode
- CFNetwork task completed successfully with HTTP 200, 214ms duration
- No command error; is_error=false, error_message=null

## Concepts
- macOS unified logging
- MusicKit
- CFNetwork
- AirPlay / external playback
- SSH log diagnostics

## Files
- `/Users/davec/Music/Music/Music Library.musiclibrary/com.apple.MusicKit/downloaded_catalog_data/MusicCatalogData.db`

_Importance: 5 · Confidence: 1_
