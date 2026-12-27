---
type: CommandRun
title: SSH log extraction from Music app on mini.local
description: Terminal command filtering unified logs for store downloads and power assertions
resource: agentmemory://observation/obs_my1h7dzj_0c7628f6f6a7
tags: ["macOS unified logging (log show)", "Music app StoreRedownloadCloudTrack", "ssh remote command execution", "powermanagement sys-prevent assertions", "commandrun"]
timestamp: 2026-12-24T11:26:13.903043+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

A terminal command SSHed into mini.local and extracted the last 5 hours of Music process logs, filtering for cloud track redownload, download, and power management events. The logs reveal a StoreRedownloadCloudTrack request to Apple's download dispatch service and poster artwork downloads cached locally, useful for diagnosing Music app cloud library behavior.

## Facts
- Ran ssh command on mini.local via terminal tool, duration 11004 ms, status ok
- Queried last 5 hours of Music process logs using log show with predicates for StoreRedownloadCloudTrack, downloadFileSpec, sys-prevent, and Download
- Captured StoreRedownloadCloudTrack(-1405657135) scheduling to https://downloaddispatch.itunes.apple.com/r/musicLibrary
- Recorded poster artwork m3u8 download from mvod.itunes.apple.com cached to ~/Library/Caches/com.apple.nsurlsessiond/Downloads/com.apple.Music/
- Observed powermanagement sys-prevent assertions for 'common' and 'download' states

## Concepts
- macOS unified logging (log show)
- Music app StoreRedownloadCloudTrack
- ssh remote command execution
- powermanagement sys-prevent assertions

_Importance: 5 · Confidence: 1_
