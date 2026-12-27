---
type: CommandRun
title: SSH log query for Music app assertions on mini.local
description: Debugging Music store cloud track redownload failures at 05:11:57-05:11:59
resource: agentmemory://observation/obs_my1he2mr_1002dec05da0
tags: ["macOS unified logging", "Music app StoreRedownloadCloudTrack", "assertion failure err -54", "XPC connection cancellation", "commandrun"]
timestamp: 2026-12-24T11:31:25.779263+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

Queried macOS unified logs on mini.local to investigate Music app behavior during a narrow two-second window. The logs reveal StoreRedownloadCloudTrack activity for track -1405657133, repeated XPC connection cancellations, and multiple critical assertion failures with error code -54, suggesting a problem with cloud track download file specifications or authentication in the Music app.

## Facts
- Ran ssh mini.local with log show filtered by process == "Music" between 2026-12-24 05:11:57 and 05:11:59
- Music process PID 34799 logged StoreRedownloadCloudTrack(-1405657133) processing base response and calling completion
- Multiple assertion failures at 05:11:57.750: err == (-54) repeated four times, plus inItem->leaf.downloadFileSpecIsValid and err == noErr
- Repeated XPC connection invalidation for com.apple.CoreAuthentication.agent and com.apple.xpc.amsaccountsd via xpc_connection_cancel()
- Command completed successfully with status ok and no error message

## Concepts
- macOS unified logging
- Music app StoreRedownloadCloudTrack
- assertion failure err -54
- XPC connection cancellation

## Files
- `mini.local`

_Importance: 5 · Confidence: 1_
