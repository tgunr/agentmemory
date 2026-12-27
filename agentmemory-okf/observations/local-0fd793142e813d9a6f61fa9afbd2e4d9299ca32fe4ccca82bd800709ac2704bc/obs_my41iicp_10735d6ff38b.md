---
type: CommandRun
title: Himalaya email search query parse error
description: himalaya envelope search failed parsing `after 2026-12-24 -s 60`
resource: agentmemory://observation/obs_my41iicp_10735d6ff38b
tags: ["himalaya email CLI", "email search query parsing", "CLI filter syntax", "commandrun"]
timestamp: 2026-12-26T06:30:17.449168+00:00
source: agentmemory
session_id: local-0fd793142e813d9a6f61fa9afbd2e4d9299ca32fe4ccca82bd800709ac2704bc
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to search emails via himalaya for messages after 2026-12-24 limited to 60 results. The query failed because himalaya's filter parser expects a logical connector (`and` or `or`) between the date filter and the `-s` limit flag, receiving `-s` directly after the date instead. This is a syntax issue in the himalaya query string, not a system failure.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default "after 2026-12-24" -s 60 2&>1 | tail -60
- Error: cannot parse search emails query `after 2026-12-24 -s 60`
- Himalaya parser requires `and` or `or` between filters; `-s` directly after date filter is invalid
- Command exit_code was 0 despite error output; wrapper status ok
- Task ID: cron:4146a8cc1cca:cfd02a7339454a55b5b55ab5e2170fdf

## Concepts
- himalaya email CLI
- email search query parsing
- CLI filter syntax

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
