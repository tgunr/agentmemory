---
type: CommandRun
title: Himalaya email search query parse error
description: Failed to parse `after 2026-12-18 and order by date desc`
resource: agentmemory://observation/obs_mxxitk6y_4d864b732b98
tags: ["himalaya", "email search query", "CLI parsing", "gmail", "commandrun"]
timestamp: 2026-12-21T17:00:23.290429+00:00
source: agentmemory
session_id: local-9c6fb80ca93ae9d36592e72aa02dbe52dca01b0a0984e5f20fb72201574c18b6
importance: 4
confidence: 1
---
# Summary

A himalaya CLI command to search Gmail emails failed with exit code 1 because the query parser could not process the trailing `and` keyword without a following search term. The malformed query `after 2026-12-18 and order by date desc` caused himalaya to expect additional input after `and`, blocking automated email retrieval for the associated cron task.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 60 "after 2026-12-18 and order by date desc" 2>&1
- Exit code: 1; status: error; duration: 1022 ms
- Error: cannot parse search emails query `after 2026-12-18 and` at query:1:21
- Parser expected space after `and` but found end of input
- Task ID: cron:4146a8cc1cca:47ae7d6da02f4e04bbdc27afde41d2db

## Concepts
- himalaya
- email search query
- CLI parsing
- gmail

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
