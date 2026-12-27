---
type: CommandRun
title: Inspected Apple Music library preferences plist
description: Ran plutil on Music Library.musiclibrary/Preferences.plist and checked Group Containers
resource: agentmemory://observation/obs_my23irz5_2fe9ffe5ba9f
tags: ["Apple Music library preferences", "plist inspection", "subscription entitlement", "commandrun"]
timestamp: 2026-12-24T21:50:56.801915+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 4
confidence: 1
---
# Summary

Inspected the Apple Music library preferences plist to examine subscription/entitlement state. The plist shows Apple Music subscription is enabled with a subscription key tied to an iTunes Store SKD entry, including renewal metadata. The Group Containers directory check found no matching music/itunes/amp containers.

## Facts
- Command: plutil -p ~/Music/Music/Music Library.musiclibrary/Preferences.plist followed by ls/grep of ~/Library/Group Containers
- Exit code 0, status ok, duration 134ms
- Plist contains ea-enabled-key = 1 and ea-subscription-key for skd://itunes.apple.com/P000000000/s1/e1
- Subscription key-data is 3342 bytes binary, renew-after 86400, renewal-time 1798190808352
- last-artist-artwork-date = 2026-12-24 09:26:56 +0000; last-census-update = -414018090
- Group Containers grep for music|itunes|amp returned no matches

## Concepts
- Apple Music library preferences
- plist inspection
- subscription entitlement

## Files
- `~/Music/Music/Music Library.musiclibrary/Preferences.plist`
- `~/Library/Group Containers/`

_Importance: 4 · Confidence: 1_
