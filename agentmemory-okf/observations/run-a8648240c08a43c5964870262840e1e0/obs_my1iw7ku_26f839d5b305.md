---
type: CommandRun
title: Inspecting sync/music processes on mini.local via SSH
description: Remote ps aux grep for rsync/sync/plex/music plus LaunchAgents listing
resource: agentmemory://observation/obs_my1iw7ku_26f839d5b305
tags: ["SSH remote process inspection", "macOS LaunchAgents", "sync daemons and Finder sync extensions", "Music.app CPU usage", "ps aux grep filtering", "commandrun"]
timestamp: 2026-12-24T12:13:31.614799+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 2
confidence: 1
---
# Summary

An SSH diagnostic command was run against the Mac mini to check for active sync, Plex, music, and rsync-related processes and to inspect LaunchAgents. It revealed Music.app and Finder sync extensions (Google Drive, Hazel) consuming resources, while the captured output was truncated before the LaunchAgents section, limiting conclusions about scheduled sync jobs.

## Facts
- SSH command executed on mini.local listing processes matching rsync|sync|plex|music and enumerating ~/Library/LaunchAgents/
- Music.app (PID 34799) running under user davec at ~40.5% CPU with ~26:24 cumulative CPU time
- Google Drive FinderSyncExtension and Hazel FinderSyncExtension processes both running for user davec
- System sync services observed: syncdefaultsd, clocksyncd, SafariBookmarksSyncAgent, CallHistorySyncHelper
- Google Drive crashpad_handler running with extensive annotation parameters; macOS reported as Version 27.0.0 (Build 26A428) arm64
- Output was truncated after the first process listing; LaunchAgents results not visible in captured output

## Concepts
- SSH remote process inspection
- macOS LaunchAgents
- sync daemons and Finder sync extensions
- Music.app CPU usage
- ps aux grep filtering

## Files
- `mini.local`

_Importance: 2 · Confidence: 1_
