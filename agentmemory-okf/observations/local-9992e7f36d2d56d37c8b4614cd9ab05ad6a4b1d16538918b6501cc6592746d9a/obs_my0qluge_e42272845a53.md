---
type: CommandRun
title: Search memories for location/weather info
description: Grep across SOUL.md and memory files for city/location terms
resource: agentmemory://observation/obs_my0qluge_e42272845a53
tags: ["memory search", "user location", "Hermes memory files", "commandrun"]
timestamp: 2026-12-23T23:01:38.798341+00:00
source: agentmemory
session_id: local-9992e7f36d2d56d37c8b4614cd9ab05ad6a4b1d16538918b6501cc6592746d9a
importance: 2
confidence: 1
---
# Summary

A grep scan of SOUL.md and memory files for location/weather-related keywords returned no user location data. The only match was an unrelated technical note about Hermes desktop Projects stored in SQLite. The default profile memories directory appears empty.

## Facts
- Command searched ~/.hermes/profiles/default/SOUL.md, ~/.hermes/profiles/default/memories/*.md, and ~/.hermes/memories/*.md for terms like "live in", "located", "city", "texas", "TX", "zip", "weather"
- Only match found was in /home/davec/.hermes/memories/MEMORY.md line 9: unrelated note about CODE patch restart and Hermes desktop Projects path
- ls of ~/.hermes/profiles/default/memories returned no files (empty directory)
- No user location or weather preference found in searched memory files

## Concepts
- memory search
- user location
- Hermes memory files

## Files
- `/home/davec/.hermes/memories/MEMORY.md`
- `/home/davec/.hermes/profiles/default/SOUL.md`

_Importance: 2 · Confidence: 1_
