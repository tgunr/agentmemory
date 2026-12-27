---
type: CommandRun
title: Inspected Music Library.musiclibrary and Preferences.plist on mini.local
description: SSH command listing the macOS Music library folder and dumping its Preferences.plist
resource: agentmemory://observation/obs_my1jlgkg_a47f0affe03e
tags: ["macOS Music library database", "plutil plist inspection", "SSH remote terminal execution", "bplist00 binary plist format", "iTunes/Music media library files (itdb, musicdb)", "commandrun"]
timestamp: 2026-12-24T12:33:09.664974+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

An SSH command inspected the remote macOS music library folder on mini.local and dumped its Preferences.plist. The library is large (Genius.itdb ~585 MB, Library.musicdb ~16 MB) and Preferences.plist holds Apple subscription/key metadata plus artwork and census timestamps. The inspection completed successfully with exit code 0; the key-data blob was treated as sensitive and not reproduced.

## Facts
- Command executed: ssh mini.local 'ls -la "$HOME/Music/Music/Music Library.musiclibrary/"; plutil -p "$HOME/Music/Music/Music Library.musiclibrary/Preferences.plist"'
- Command succeeded with exit code 0 in ~1432 ms; no error output
- Library.musicdb is 16,287,038 bytes; Genius.itdb is 585,560,064 bytes; Extras.itdb is 1,855,488 bytes; Application.musicdb is 355 bytes; Library Preferences.musicdb is 1,577 bytes; sentinel is 8 bytes
- Preferences.plist is 3,634 bytes and contains ea-enabled-key = 1 and an ea-subscription-key entry keyed by skd://itunes.apple.com/P000000000/s1/e1
- That subscription entry has key-data of 3342 bytes in bplist00 binary plist format, renew-after 86400, and renewal-time 1798190808352
- Preferences.plist also records last-artist-artwork-date = 2026-12-24 09:26:56 +0000 and last-census-update = -414018090

## Concepts
- macOS Music library database
- plutil plist inspection
- SSH remote terminal execution
- bplist00 binary plist format
- iTunes/Music media library files (itdb, musicdb)

## Files
- `$HOME/Music/Music/Music Library.musiclibrary/`
- `$HOME/Music/Music/Music Library.musiclibrary/Preferences.plist`
- `$HOME/Music/Music/Music Library.musiclibrary/Library.musicdb`
- `$HOME/Music/Music/Music Library.musiclibrary/Genius.itdb`
- `$HOME/Music/Music/Music Library.musiclibrary/Extras.itdb`
- `$HOME/Music/Music/Music Library.musiclibrary/Application.musicdb`
- `$HOME/Music/Music/Music Library.musiclibrary/Library Preferences.musicdb`
- `$HOME/Music/Music/Music Library.musiclibrary/sentinel`

_Importance: 5 · Confidence: 1_
