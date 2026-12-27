---
type: discovery
title: Music library dump parsed: 42109 tracks with status breakdown
description: Parsed /tmp/hermes-music/libdump.txt into ID and STATUS sections
resource: agentmemory://observation/obs_my458vkc_1044a8fd1d30
tags: ["music library inventory", "status distribution", "data parsing", "discovery"]
timestamp: 2026-12-26T08:14:46.476176+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

A Python script parsed the library dump text file and confirmed 42109 track IDs with a status breakdown dominated by matched and uploaded tracks. This establishes the baseline inventory and status distribution for the music library analysis.

## Facts
- Total track IDs: 42109 (header count matches parsed ID list)
- Status distribution: matched 26105, uploaded 9897, subscription 5514, purchased 468, no longer available 125, empty 2
- IDs range example: first 55DD6F30C67B9E52, last E8577653BFD8C0BB
- File location: /tmp/hermes-music/libdump.txt

## Concepts
- music library inventory
- status distribution
- data parsing

## Files
- `/tmp/hermes-music/libdump.txt`

_Importance: 4 · Confidence: 1_
