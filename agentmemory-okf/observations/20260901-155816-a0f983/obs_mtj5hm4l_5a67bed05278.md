---
type: CommandRun
title: Count AI model-named files across OKF data directories
description: Terminal find/grep inventory of filenames in incoming, raw, and bundle dirs
resource: agentmemory://observation/obs_mtj5hm4l_5a67bed05278
tags: ["filename pattern matching", "data directory inventory", "OKF dataset", "commandrun"]
timestamp: 2026-09-01T20:59:35.104598+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 5
confidence: 1
---
# Summary

A terminal command inventoried filenames up to depth 2 across three OKF data directories, counting occurrences of AI model names. Abacus is the most prevalent with 866 files, followed by claude (293) and grok (121); chatgpt and openai had no matches. This reveals abacus-related data dominates the consolidated OKF dataset.

## Facts
- Searched ~/data/consolidated-okf/incoming, ~/data/consolidated-okf/raw, ~/data/consolidated-okf/bundle with maxdepth 2
- Matched filenames containing grok|claude|chatgpt|openai|abacus
- abacus: 866 occurrences
- claude: 293 occurrences
- grok: 121 occurrences
- chatgpt and openai: 0 occurrences (absent from output)
- Exit code: 0

## Concepts
- filename pattern matching
- data directory inventory
- OKF dataset

## Files
- `~/data/consolidated-okf/incoming`
- `~/data/consolidated-okf/raw`
- `~/data/consolidated-okf/bundle`

_Importance: 5 · Confidence: 1_
