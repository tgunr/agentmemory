---
type: CommandRun
title: YouTube ID mapping for Three Dog Night songs via yt-dlp search
description: Post-tool-call output from execute_code mapping 10 existing video IDs to newly searched YouTube IDs
resource: agentmemory://observation/obs_mxz1ewte_bbf682c20368
tags: ["yt-dlp YouTube search", "video ID remapping", "media catalog migration", "commandrun"]
timestamp: 2026-12-22T18:28:38.690697+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 5
confidence: 1
---
# Summary

A Python script used yt-dlp to search YouTube for 10 Three Dog Night tracks by title, stripping "(Album Version)" suffixes, and successfully mapped each original video ID to a newly discovered YouTube ID with title and duration. All 10 searches returned results, providing updated video references for a media catalog or playlist migration.

## Facts
- Script searched YouTube for 10 Three Dog Night songs using yt-dlp ytsearch1 and matched all 10 to new video IDs
- Mappings include: ieXn7Tb7IoA → bBY0TVLPl38 (On The Way Back Home, 255s), UePCDkouNf8 → cHGQb1PEU_U (Midnight Runaway, 329s)
- Additional mappings: k2ANB6oh09Y → -Q2V1sJmu7o (Ridin' Thumb, 251s), PEy6968xO-I → 4f65mO146Zo (Black And White, 230s)
- TjmOGtTBU78 → Pjo-Yqwaso0 (Going In Circles, 187s), qRO7Kh2SD30 → 2r4iIEFsrZQ (Into My Life, 274s)
- 9nraC4mRlzY → xWlFXGSrJgA (Sitting In Limbo, 300s), qQveXNnbkN8 → opMGb059DYU (Mind Over Matter, 177s)
- utFb4VbTMvY → 1BNGGs8i2oM (Chained, 315s), --LeQjpyHp8 → M_hheB2d-oI (Put Out The Light, 146s)
- Command completed successfully with exit_code 0, total duration 20.7s, code execution ~16.1s

## Concepts
- yt-dlp YouTube search
- video ID remapping
- media catalog migration

## Files
- `execute_code`

_Importance: 5 · Confidence: 1_
