---
type: CommandRun
title: Himalaya email search fails due to flag placement
description: --page-size incorrectly included inside quoted query string
resource: agentmemory://observation/obs_my42l8ju_865b47b5de1c
tags: ["himalaya CLI", "email search", "argument parsing", "commandrun"]
timestamp: 2026-12-26T07:00:24.330289+00:00
source: agentmemory
session_id: local-bc18b095a8d49550091eaa9194834b10b386e7066ec74852dbc98e9dc8c16bd4
importance: 3
confidence: 1
---
# Summary

The himalaya envelope search command failed because --page-size 60 was positioned after the quoted search query, causing himalaya to interpret it as part of the query string. The flag needs to be moved before the query argument to be recognized as a CLI option.

## Facts
- Command: himalaya envelope search --account default 'after 2026-12-25' --page-size 60
- Error: cannot parse search emails query `after 2026-12-25 --page-size 60`
- The --page-size flag was parsed as part of the search query because it followed the quoted query argument
- Flags must be placed before the quoted query argument

## Concepts
- himalaya CLI
- email search
- argument parsing

_Importance: 3 · Confidence: 1_
