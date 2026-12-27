---
type: CommandRun
title: Extracted filtered Music app logs via SSH
description: Ran log show on mini.local for Music process during 03:29:14-03:29:25
resource: agentmemory://observation/obs_my1jjlxz_131180dca649
tags: ["macOS unified logging", "Apple Music StoreRedownloadCloudTrack", "amp.storeservices", "ADIOTPRequest error -45061", "power management assertions", "commandrun"]
timestamp: 2026-12-24T12:31:43.319624+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

A terminal command extracted filtered Music app logs from mini.local via SSH, capturing StoreRedownloadCloudTrack activity that initiated a music track download from Apple's download dispatch server. The logs show an ADI provisioning error (-45061) but the redownload processing completed, with power management assertions for download activity. Output was filtered to exclude noisy frameworks and saved to /tmp/music_0329.txt.

## Facts
- SSH command executed on mini.local using /usr/bin/log show with predicate process == "Music"
- Time window: 2026-12-24 03:29:14 to 2026-12-24 03:29:25, output saved to /tmp/music_0329.txt
- StoreRedownloadCloudTrack(-1405657135) created, scheduled, processed base response, and called completion
- Download URL: https://downloaddispatch.itunes.apple.com/r/musicLibrary
- ADIOTPRequest failed with error -45061 from com.apple.storeservices:adi_provisioning
- Power management sys-prevent/sys-allow assertions recorded for 'download'
- Command completed successfully: exit_code 0, duration 3506 ms

## Concepts
- macOS unified logging
- Apple Music StoreRedownloadCloudTrack
- amp.storeservices
- ADIOTPRequest error -45061
- power management assertions

## Files
- `/tmp/music_0329.txt`

_Importance: 5 · Confidence: 1_
