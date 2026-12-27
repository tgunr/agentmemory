---
type: CommandRun
title: Queried Apple Music for tracks with unknown cloud status
description: AppleScript against Music app library playlist 1
resource: agentmemory://observation/obs_my42mf94_548f4dc6b64d
tags: ["AppleScript", "Apple Music library", "cloud status unknown", "unmatched tracks", "commandrun"]
timestamp: 2026-12-26T07:01:19.672237+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

Ran an AppleScript against the Music app library to enumerate tracks whose cloud status is "unknown". It returned 8 tracks, all with no local location (MISSING), indicating they are unmatched/cloud-only entries with numeric track names. This is a diagnostic step for the Hermes music cleanup workflow.

## Facts
- Found 8 tracks with cloud status "unknown"
- All 8 have MISSING location (cloud-only/unmatched, no local file)
- Track names (numeric): 16317603223450407115, 12959723869137041041, 1354822670068275987, 687600710586478384, 4202943911048818688, 12824419776445275884, 17590270108592016806, 11747051821051218977
- Associated artists/labels: AI Vinyl Collection, Desert Guitar, Dominik Dudek, Elvina, Luna Azul, The Red Clay Strays, Rockin' Jukebox, Three Dog Night
- Script saved to /tmp/hermes-music/count_unknown.applescript; osascript approved by user

## Concepts
- AppleScript
- Apple Music library
- cloud status unknown
- unmatched tracks

## Files
- `/tmp/hermes-music/count_unknown.applescript`

_Importance: 5 · Confidence: 1_
