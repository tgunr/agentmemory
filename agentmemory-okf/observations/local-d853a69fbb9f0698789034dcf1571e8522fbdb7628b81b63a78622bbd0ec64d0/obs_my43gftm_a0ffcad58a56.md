---
type: discovery
title: Apple Music library cloud-status inventory across playlists
description: osascript queried four Music playlists reporting counts and per-track cloud status/location
resource: agentmemory://observation/obs_my43gftm_a0ffcad58a56
tags: ["Apple Music cloud matching", "Music.app osascript automation", "library inventory", "discovery"]
timestamp: 2026-12-26T07:24:40.090521+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

Queried Apple Music via osascript for four playlists to inventory cloud matching state. Most tracks across Download Matches, Purchased, and Uploaded playlists report MISSING locations, while only a handful in Downloaded Matches retain local file paths. This indicates large numbers of cloud-matched/purchased/uploaded tracks lack local files on this machine.

## Facts
- Downloaded Matches playlist contains 5 tracks with mixed statuses (uploaded, matched) and some missing locations
- Download Matches playlist contains 35997 tracks, all status "matched", all locations MISSING
- Purchased playlist contains 469 tracks, all status "purchased", all locations MISSING
- Uploaded playlist contains 9897 tracks, all status "uploaded", all locations MISSING
- Cloud statuses observed: uploaded, matched, purchased
- Locations reported as POSIX-style paths (alpha:music:...), "missing value", or "MISSING"
- Example matched tracks include A-Ha album "Hunting High And Low" with missing locations

## Concepts
- Apple Music cloud matching
- Music.app osascript automation
- library inventory

_Importance: 5 · Confidence: 1_
