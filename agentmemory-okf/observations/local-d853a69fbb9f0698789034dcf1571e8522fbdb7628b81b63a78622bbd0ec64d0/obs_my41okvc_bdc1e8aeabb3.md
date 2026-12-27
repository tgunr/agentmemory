---
type: CommandRun
title: Web search on Music.app AppleScript cloud status properties
description: Searched for Music.app AppleScript dictionary, cloud status property eClS, smart playlist rules, and duplicate download behavior
resource: agentmemory://observation/obs_my41okvc_bdc1e8aeabb3
tags: ["AppleScript", "Music.app", "cloud status eClS", "iCloud Music Library", "smart playlist", "commandrun"]
timestamp: 2026-12-26T06:35:00.648394+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

Ran three web searches via hermes_tools.web_search to investigate Music.app AppleScript capabilities around iCloud cloud status, smart playlist rules for matched tracks, and duplicate download handling. Results confirmed the `cloud status` property (eClS, read-only) tracks iCloud status, revealed that prerelease tracks cannot be played, and surfaced relevant documentation and forum discussions for building Music automation.

## Facts
- Music.app AppleScript track property `cloud status` is type `eClS`, read-only, describes iCloud status of the track
- The `download` command downloads a cloud track or playlist in Music.app AppleScript
- Unreleased tracks report `cloud status = prerelease`, and playing them does nothing
- Smart playlist rule \"Cloud Status\" \"is Matched\" exists for filtering matched tracks
- Reading `disliked` on Apple Music cloud tracks raises \"A descriptor type mismatch occurred\"
- Sources include applescript-hub music.md, Apple Developer Forums thread 844902, MacOS-Config platform-notes.md, applemusic-mcp, MacScripter JSON export thread, and Reddit AppleMusic
- Search executed via hermes_tools.web_search with limit=5 per query, duration 5644ms, status ok

## Concepts
- AppleScript
- Music.app
- cloud status eClS
- iCloud Music Library
- smart playlist

## Files
- `https://github.com/jiweiqi/applescript-hub/blob/main/app-dictionaries/music.md`
- `https://developer.apple.com/forums/thread/844902`
- `https://raw.githubusercontent.com/Shyboy0499/MacOS-Config/main/MusicTUI/docs/platform-notes.md`
- `https://agentsllm.dev/skill/applemusic-mcp`
- `https://www.macscripter.net/t/json-export-of-a-music-app-properties-record/74376`
- `https://www.reddit.com/r/AppleMusic/comments/1as9fq1/comment/kqp06ef/`

_Importance: 5 · Confidence: 1_
