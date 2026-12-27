---
type: CommandRun
title: AppleScript queries Apple Music playlist counts via terminal
description: osascript enumerates Music app smart playlists and track counts
resource: agentmemory://observation/obs_my41opwc_58a84efddfd5
tags: ["AppleScript", "Music app automation", "playlist enumeration", "macOS automation", "commandrun"]
timestamp: 2026-12-26T06:35:07.164737+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 3
confidence: 1
---
# Summary

A terminal command ran an AppleScript against the Music app to inspect smart playlists related to downloads, purchases, uploads, and duplicates. It successfully retrieved track counts for eight playlists, revealing a large Download Matches library (35997 tracks) and empty Waiting/Apple Music Duplicate playlists. The operation completed without errors.

## Facts
- Command used osascript to tell application "Music" and iterate over playlist names
- Download Matches playlist has 35997 tracks, kind=none
- Download Apple Music and Downloaded Apple Music each have 5495 tracks
- Purchased playlist has 469 tracks; Uploaded has 9897 tracks
- Waiting and Apple Music Duplicate playlists have 0 tracks each
- Command exited with code 0 in 668ms; no error returned

## Concepts
- AppleScript
- Music app automation
- playlist enumeration
- macOS automation

_Importance: 3 · Confidence: 1_
