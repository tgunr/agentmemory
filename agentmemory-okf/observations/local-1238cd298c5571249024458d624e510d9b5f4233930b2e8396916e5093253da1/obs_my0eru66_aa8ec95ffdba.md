---
type: CommandRun
title: himalaya email search query syntax error
description: Terminal command attempted to search emails after 2026-12-21
resource: agentmemory://observation/obs_my0eru66_aa8ec95ffdba
tags: ["himalaya CLI email search", "command-line argument parsing", "shell quoting", "commandrun"]
timestamp: 2026-12-23T17:30:22.974944+00:00
source: agentmemory
session_id: local-1238cd298c5571249024458d624e510d9b5f4233930b2e8396916e5093253da1
importance: 5
confidence: 1
---
# Summary

A terminal command using himalaya CLI failed to parse the email search query because --page-size was included inside the quoted filter string. The himalaya CLI does not accept flags within the query expression; it expects and/or/end-of-input between filters. The shell command itself exited successfully (exit code 0) even though the email search returned an error.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope search --account default "after 2026-12-21" --page-size 100
- himalaya returned parse error: cannot parse search emails query, expected space between filters, 'and', 'or', or end of input
- The --page-size flag was incorrectly placed inside the quoted query string instead of as a separate CLI argument
- Command exit code was 0 despite himalaya reporting an error; duration 941ms
- ANSI escape code stripping was applied via sed pipeline

## Concepts
- himalaya CLI email search
- command-line argument parsing
- shell quoting

_Importance: 5 · Confidence: 1_
