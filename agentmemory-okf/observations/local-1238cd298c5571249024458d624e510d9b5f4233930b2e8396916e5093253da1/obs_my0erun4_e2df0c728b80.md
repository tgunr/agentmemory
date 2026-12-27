---
type: CommandRun
title: Himalaya email search fails due to flag placement in query
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_my0erun4_e2df0c728b80
tags: ["CLI flag parsing", "himalaya email client", "email search query syntax", "commandrun"]
timestamp: 2026-12-23T17:30:23.584985+00:00
source: agentmemory
session_id: local-1238cd298c5571249024458d624e510d9b5f4233930b2e8396916e5093253da1
importance: 4
confidence: 1
---
# Summary

A himalaya CLI envelope search for Gmail emails after 2026-12-21 failed because the --page-size flag was placed after the quoted query, causing the query parser to treat --page-size 100 as search filters. The parser rejected the leading dash, suggesting the flag should be repositioned before the query or the command syntax adjusted.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope search --account gmail "after 2026-12-21" --page-size 100 2&gt;1 | sed 's/\x1b\[[0-9;]*m//g'
- Error: cannot parse search emails query `after 2026-12-21 --page-size 100`; parser found '-' where it expected space, `and`, `or`, or end of input
- --page-size 100 was consumed as part of the search query instead of being treated as a CLI flag
- Task ID: cron:4146a8cc1cca:4defa88cd85e478b8b7a5d0f63851d11; timestamp: 2026-12-23T17:30:23.584985+00:00
- Command exited with code 0 (due to pipe), error null in wrapper, is_error: false

## Concepts
- CLI flag parsing
- himalaya email client
- email search query syntax

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
