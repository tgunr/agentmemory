---
type: CommandRun
title: Inspected Music.app codesign entitlements on mini.local
description: SSH remote codesign dump filtered for sandbox/file/music/media entitlements
resource: agentmemory://observation/obs_my1hheis_0b64f74760e3
tags: ["codesign entitlements", "macOS app sandbox", "SSH remote command execution", "Apple Music app entitlements", "commandrun"]
timestamp: 2026-12-24T11:34:01.156237+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

The agent inspected the entitlement profile of Apple's Music app on the remote macOS host mini.local to understand its privileged capabilities. The codesign dump revealed a large set of public and private entitlements, which is useful for diagnosing sandbox or entitlement restrictions.

## Facts
- Ran over SSH to mini.local: codesign -d --entitlements :- /System/Applications/Music.app, piping through tr and grep for sandbox, file, music, and media keys, limited to 40 lines.
- Output is an XML property list containing entitlements for Apple Music, including application-identifier com.apple.Music and ubiquity-kvstore-identifier com.apple.Music.
- Entitlements include media/amp client keys (com.apple.amp.artwork.client, com.apple.amp.library.client, com.apple.amp.devices.client), media remote controls, payment/card-on-file, and numerous com.apple.private.* entitlements such as applemediaservices, audio notification-wake-audio, commerce, familycircle, and ids.session.
- A restricted application group is declared: com.apple.SonicKit; the output was truncated before the full plist was shown.

## Concepts
- codesign entitlements
- macOS app sandbox
- SSH remote command execution
- Apple Music app entitlements

## Files
- `/System/Applications/Music.app`

_Importance: 3 · Confidence: 1_
