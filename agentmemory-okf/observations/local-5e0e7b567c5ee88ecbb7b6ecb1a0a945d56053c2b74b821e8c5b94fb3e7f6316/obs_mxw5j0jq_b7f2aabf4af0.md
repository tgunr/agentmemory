---
type: CommandRun
title: Himalaya email search query parse error
description: post_tool_call hook: terminal command failed
resource: agentmemory://observation/obs_mxw5j0jq_b7f2aabf4af0
tags: ["Himalaya CLI", "email search query parsing", "command-line argument quoting", "commandrun"]
timestamp: 2026-12-20T18:00:30.086701+00:00
source: agentmemory
session_id: local-5e0e7b567c5ee88ecbb7b6ecb1a0a945d56053c2b74b821e8c5b94fb3e7f6316
importance: 5
confidence: 1
---
# Summary

A Himalaya email search command failed because the `-s 100` limit flag was placed inside the quoted search query argument. The query parser interpreted `-s 100` as part of the date filter expression instead of a separate option, producing a parse error at position 36 and exit code 1 after 896ms.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default "date 2026-12-19 or date 2026-12-20" -s 100 2&1
- Error: cannot parse search emails query `date 2026-12-19 or date 2026-12-20 -s 100`
- Parse error at position 36: found `-` expected space between filters, `and`, `or`, or end of input
- Exit code: 1, status: error, duration: 896ms, is_error: true
- Cause: `-s 100` was placed inside the quoted query string, so Himalaya treated it as part of the search filter rather than a separate option
- Task ID: cron:4146a8cc1cca:a7da2d5fc6774e1dba1d8f0394a5c730

## Concepts
- Himalaya CLI
- email search query parsing
- command-line argument quoting

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
