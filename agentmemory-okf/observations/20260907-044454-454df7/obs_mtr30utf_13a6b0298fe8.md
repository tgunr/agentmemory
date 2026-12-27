---
type: CommandRun
title: Python script extracts Apple Music artist top-songs from JSON
description: Ran python3 -c in /Users/davec/apple-music-add-all to parse /tmp/views.json
resource: agentmemory://observation/obs_mtr30utf_13a6b0298fe8
tags: ["JSON parsing", "Apple Music API response structure", "Python json module", "commandrun"]
timestamp: 2026-09-07T10:12:43.391254+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 3
confidence: 1
---
# Summary

A Python one-liner loaded /tmp/views.json, extracted the first artist entry, and printed details about the artist's top-songs view. The artist "Voltage vault rock 'n' roll music" has 10 top songs; the script displayed the first 8 with track names, album names (all singles), and durations ranging from 173 to 239 seconds. This confirms the JSON structure for artist views and top-songs data in the apple-music-add-all project.

## Facts
- Artist: Voltage vault rock 'n' roll music
- Top-songs count: 10 tracks in the top-songs view
- Printed first 8 songs with name, album name, and duration in seconds
- Source JSON file: /tmp/views.json
- Working directory: /Users/davec/apple-music-add-all
- Command exit code: 0, no errors

## Concepts
- JSON parsing
- Apple Music API response structure
- Python json module

## Files
- `/tmp/views.json`

_Importance: 3 · Confidence: 1_
