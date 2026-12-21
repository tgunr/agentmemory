---
type: CommandRun
title: himalaya email search query failed to parse
description: terminal command returned syntax error for date filter with -s flag
resource: agentmemory://observation/obs_mxwjgq6f_2ca7ad58d5a6
tags: ["himalaya email CLI", "command line query syntax parsing", "email search filter", "commandrun"]
timestamp: 2026-12-21T00:30:37.959768+00:00
source: agentmemory
session_id: local-2814a9d36deaa12237bb17b6c1cad46c90cc32fead3ac63a5a1d9b062aca1f14
importance: 3
confidence: 1
---
# Summary

A terminal command using himalaya to search emails failed because the query `after 2026-12-18 -s 100` was malformed. The CLI requires spaces between filters or logical connectors like `and`/`or` before `-s`, but none were present. Despite the error, the process exited with code 0 and the wrapper reported success.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default after 2026-12-18 -s 100 order by date desc 2&>1 | tail -40
- Error: cannot parse search emails query `after 2026-12-18 -s 100`
- Parser found `-` where it expected a space between filters, `and`, `or`, or end of input
- Exit code was 0 despite the parse error; tool status reported ok/is_error false
- Task ID: cron:4146a8cc1cca:af54b76aff3a49b6aaeff88ee9026a71

## Concepts
- himalaya email CLI
- command line query syntax parsing
- email search filter

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
