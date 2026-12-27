---
type: CommandRun
title: Himalaya email search query parse error
description: terminal command failed due to misplaced --page-size flag inside quoted query
resource: agentmemory://observation/obs_mxxo6myu_228d5bef3a40
tags: ["himalaya CLI", "email search query syntax", "CLI argument parsing", "commandrun"]
timestamp: 2026-12-21T19:30:31.494975+00:00
source: agentmemory
session_id: local-30b78680494afdfdbd58c54a9366622ccef3f5d3b437d0413740a125d35afc2f
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to search emails using the himalaya CLI with the query "not flag seen" and page-size 40, but the --page-size flag was placed inside the quoted query argument, causing himalaya to fail parsing the search query. The error indicates that --page-size should be a separate CLI flag, not part of the search filter string.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default "not flag seen" --page-size 40 2>&1 | tail -45
- Himalaya error: cannot parse search emails query `not flag seen --page-size 40`
- Cause: --page-size 40 was included inside the quoted search query string instead of as a separate CLI flag
- Himalaya expects `and`, `or`, space between filters, or end of input after filters
- Wrapper exit code: 0; tool output contains himalaya parse error
- Account used: default

## Concepts
- himalaya CLI
- email search query syntax
- CLI argument parsing

_Importance: 3 · Confidence: 1_
