---
type: CommandRun
title: macOS log query for Music app permission events
description: Ran log show filtering Music/tccd/sandboxd for deny and file operation keywords
resource: agentmemory://observation/obs_my21yjup_2eb9a1662c46
tags: ["macOS unified logging", "log show command", "TCC permissions", "sandboxd", "Music app diagnostics", "commandrun"]
timestamp: 2026-12-24T21:07:13.537201+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 3
confidence: 1
---
# Summary

A terminal command queried macOS unified logs between 14:15:50 and 14:16:30 on 2026-12-24, targeting Music, tccd, and sandboxd processes for permission-related events. The output contained only Music app network and audio activity (store services, TLS/QUIC connections, CoreMedia Bluetooth clock), with no deny or permission errors found, indicating normal operation during the sampled window.

## Facts
- Command: log show --start "2026-12-24 14:15:50" --end "2026-12-24 14:16:30" --predicate 'process == "Music" OR process == "tccd" OR process == "sandboxd"'
- Filters: grep -iE deny|denied|alpha|volumes|open|create|mkdir|write|permission|EACCES|EPERM; excluded MediaPlaybackCore, FigPlayer, FigStream, MusicKit, MediaRemote, SiriEntity, CFNetwork, LocalAuthentication, ShareSheet
- Tool: terminal, device: user, status: ok, duration: 2480ms, no error
- Output shows Music app store requests (StoreBag, StoreSendMetrics, StorePlatformLookup), QUIC/TLS connections, and CoreMedia Bluetooth audio device clock creation (DC-E5-41-5F-10-5D:output)
- No permission denials or sandbox violations appeared in the filtered output

## Concepts
- macOS unified logging
- log show command
- TCC permissions
- sandboxd
- Music app diagnostics

## Files
- `terminal`

_Importance: 3 · Confidence: 1_
