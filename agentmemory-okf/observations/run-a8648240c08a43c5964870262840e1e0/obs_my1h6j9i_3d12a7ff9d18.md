---
type: CommandRun
title: SSH log query for Music app download activity on mini.local
description: Ran log show via SSH filtering Music process logs between 05:11:57 and 05:11:59
resource: agentmemory://observation/obs_my1h6j9i_3d12a7ff9d18
tags: ["macOS unified logging", "Music App Store redownload", "ADIOTP", "LocalAuthentication", "power management assertions", "commandrun"]
timestamp: 2026-12-24T11:25:34.086140+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

Diagnostic SSH command queried macOS unified logs for the Music app around a redownload event. Logs show StoreRedownloadCloudTrack(-1405657133) initiating a download from downloaddispatch.itunes.apple.com, encountering an ADIOTPRequest error (-45061), LocalAuthentication challenges, cookie retrieval, and a downloadFileSpecIsValid assertion failure. This matters for debugging why a Music Store cloud track redownload may have failed or been interrupted.

## Facts
- Command executed: ssh mini.local '/usr/bin/log show --start "2026-12-24 05:11:57" --end "2026-12-24 05:11:59" --style compact --info --predicate "process == \"Music\"" ... | grep -i -E "download|Store|file|disk|write|create" | grep -v -E "SiriRepresentation|MPCExternalPlayback|SOD returned|com.apple.network|CFNetwork:|xcode|MusicKit:Model" | tail -60'
- Process: Music[34799] on mini.local
- StoreRedownloadCloudTrack(-1405657133) created, scheduled, and called completion
- Download URL: https://downloaddispatch.itunes.apple.com/r/musicLibrary
- ADIOTPRequest failed with error -45061
- Assertion failure: (inItem->leaf.downloadFileSpecIsValid) at 05:11:57.750
- Power management sys-prevent/sys-allow assertions for 'download' observed
- LocalAuthentication contexts created (cid:645, 647, 649, 651)
- 44 cookies fetched for iTunesStore account
- Command completed successfully (status: ok, duration: 2291ms)

## Concepts
- macOS unified logging
- Music App Store redownload
- ADIOTP
- LocalAuthentication
- power management assertions

## Files
- `mini.local (remote host via SSH)`

_Importance: 5 · Confidence: 1_
