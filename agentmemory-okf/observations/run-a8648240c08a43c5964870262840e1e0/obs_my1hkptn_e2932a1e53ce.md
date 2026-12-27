---
type: CommandRun
title: Inspected Music app AppleScript download/cloud API
description: SSH sdef query against macOS Music app on mini.local
resource: agentmemory://observation/obs_my1hkptn_e2932a1e53ce
tags: ["AppleScript", "sdef", "Music app scripting", "cloud download", "iCloud status", "commandrun"]
timestamp: 2026-12-24T11:36:35.771679+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

An SSH command queried the AppleScript dictionary of /System/Applications/Music.app and filtered for download and cloud terms. It confirmed scripting hooks for downloading cloud tracks or playlists and for reading iCloud and downloader metadata, which is useful for automation.

## Facts
- The SSH command exited with code 0 and no error.
- sdef exposed a download command with code hookDwnl and description 'download a cloud track or playlist'.
- The download command accepts a direct parameter of type item described as 'the shared track, URL track or playlist to download'.
- The downloaded property uses code pDlA, is boolean and read-only, and its description refers to whether artwork was downloaded by Music.
- The cloud status property uses code pClS, type eClS, is read-only, and describes the iCloud status of the track.
- The downloader account property uses code pDAI and the downloader name property uses code pDNm; both are read-only text fields for the account and person who downloaded the track.
- The returned command names include print, close, count, delete, duplicate, exists, make, move, open, run, quit, save, add, back track, convert, download, export, fast forward, next track, pause, play, playpause, previous track, refresh, resume, reveal, rewind, search, select, stop, and open location.

## Concepts
- AppleScript
- sdef
- Music app scripting
- cloud download
- iCloud status

## Files
- `/System/Applications/Music.app`

_Importance: 3 · Confidence: 1_
