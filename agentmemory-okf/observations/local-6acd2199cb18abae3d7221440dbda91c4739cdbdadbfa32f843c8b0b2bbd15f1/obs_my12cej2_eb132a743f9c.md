---
type: CommandRun
title: Himalaya email search fails due to malformed query syntax
description: post_tool_call hook, terminal tool, cron task
resource: agentmemory://observation/obs_my12cej2_eb132a743f9c
tags: ["himalaya email CLI", "email search query parsing", "shell pipeline exit code masking", "commandrun"]
timestamp: 2026-12-24T04:30:13.646727+00:00
source: agentmemory
session_id: local-6acd2199cb18abae3d7221440dbda91c4739cdbdadbfa32f843c8b0b2bbd15f1
importance: 4
confidence: 1
---
# Summary

A himalaya CLI email search for the default account was run with query "after 2026-12-21" and a -s 50 limit. Himalaya rejected the combined query string because -s is not valid inside the search expression; it expected a separator or end of input. The shell pipeline returned exit code 0 from head, so the error was only visible in stdout, not the exit status.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope search --account default "after 2026-12-21" -s 50 2>>1 | head -60
- Himalaya error: cannot parse search emails query `after 2026-12-21 -s 50`, found '-' where space, `and`, `or`, or end of input was expected
- Exit code reported 0 because pipeline status came from `head`, masking the himalaya failure
- Task ID: cron:4146a8cc1cca:2d087d3960ff49df8cc26ddd87416c4a, duration: 831ms, hook status: ok
- The `-s 50` limit flag was appended directly into the query string instead of being passed as a separate himalaya option

## Concepts
- himalaya email CLI
- email search query parsing
- shell pipeline exit code masking

_Importance: 4 · Confidence: 1_
