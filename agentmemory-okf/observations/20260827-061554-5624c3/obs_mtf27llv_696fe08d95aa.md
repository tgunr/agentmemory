---
type: discovery
title: User identity and remote finance project location
description: Stored in memory for future sessions
resource: agentmemory://observation/obs_mtf27llv_696fe08d95aa
tags: ["remote Mac", "ssh pro.local", "finance project structure", "USAA", "discovery"]
timestamp: 2026-08-30T00:16:44.319790+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 8
confidence: 1
---
# Summary

A memory entry was added recording the user's identity and the location of their finance project on a remote Mac. Future interactions should treat pro.local as the host for project files and use ssh to access them.

## Facts
- User is Dave Carlton (email davec@mac.com)
- Personal finance involves USAA (checking + credit card) and PayPal
- Finance project lives on a remote Mac accessed via `ssh pro.local`, not the local machine
- Project root: pro.local:~/Documents/Finance/USAA with subdirs raw/, processed/, analysis/, exports/
- New exports are in ~/Downloads on pro.local
- Files referenced 'on pro.local' must be accessed via `ssh pro.local '...'`

## Concepts
- remote Mac
- ssh pro.local
- finance project structure
- USAA

_Importance: 8 · Confidence: 1_
