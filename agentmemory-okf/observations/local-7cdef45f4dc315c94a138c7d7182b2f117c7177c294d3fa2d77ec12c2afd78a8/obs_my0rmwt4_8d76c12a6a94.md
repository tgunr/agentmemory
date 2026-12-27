---
type: CommandRun
title: Himalaya email search failed due to query flag parsing error
description: Searched unseen emails after 2026-12-23 on default and gmail accounts
resource: agentmemory://observation/obs_my0rmwt4_8d76c12a6a94
tags: ["himalaya CLI", "email search", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-23T23:30:28.120558+00:00
source: agentmemory
session_id: local-7cdef45f4dc315c94a138c7d7182b2f117c7177c294d3fa2d77ec12c2afd78a8
importance: 2
confidence: 1
---
# Summary

A terminal command attempted to search for unseen emails after 2026-12-23 using the himalaya CLI on two accounts (default and gmail). The --page-size 40 argument was placed after the quoted query, causing himalaya to treat it as part of the search filter string rather than a CLI flag, resulting in a parse error for both accounts. The shell pipeline still exited with code 0.

## Facts
- Command: himalaya envelope search --account default "after 2026-12-23 and flag unseen" --page-size 40
- Same command run for --account gmail
- Error: cannot parse search emails query `after 2026-12-23 and flag unseen --page-size 40`
- Himalaya interpreted --page-size 40 as part of the query string, not a flag
- Parser error: found '-' expected space between filters, `and`, `or`, or end of input
- Both accounts produced identical parse errors
- Tool exit code was 0 despite himalaya errors; duration 1091ms

## Concepts
- himalaya CLI
- email search
- command-line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
