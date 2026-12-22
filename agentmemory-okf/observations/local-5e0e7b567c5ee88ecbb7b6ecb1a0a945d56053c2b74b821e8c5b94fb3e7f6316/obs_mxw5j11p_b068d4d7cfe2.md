---
type: CommandRun
title: himalaya envelope search fails due to misplaced -s flag
description: CLI email search query parse error
resource: agentmemory://observation/obs_mxw5j11p_b068d4d7cfe2
tags: ["himalaya CLI", "command-line argument parsing", "email search query syntax", "commandrun"]
timestamp: 2026-12-20T18:00:30.733056+00:00
source: agentmemory
session_id: local-5e0e7b567c5ee88ecbb7b6ecb1a0a945d56053c2b74b821e8c5b94fb3e7f6316
importance: 4
confidence: 1
---
# Summary

The himalaya CLI envelope search command failed with exit code 1 because the `-s 100` limit flag was included inside the quoted search query string. The query parser treated `-s 100` as part of the email search expression and rejected the leading `-` character, suggesting proper separation of CLI flags from the query string.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail "date 2026-12-19 or date 2026-12-20" -s 100 2&>1
- Exit code: 1, duration: 587 ms, tool call ID: call_24ac9d5b29ca38b365b025c5
- Error: cannot parse search emails query `date 2026-12-19 or date 2026-12-20 -s 100`
- Parser error: found '-' expected space between filters, `and`, `or`, or end of input
- Root cause: -s 100 was placed inside the quoted query string instead of as a separate CLI flag

## Concepts
- himalaya CLI
- command-line argument parsing
- email search query syntax

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
