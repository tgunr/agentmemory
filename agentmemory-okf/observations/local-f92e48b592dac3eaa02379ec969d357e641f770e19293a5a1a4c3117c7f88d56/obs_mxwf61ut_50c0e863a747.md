---
type: CommandRun
title: himalaya envelope search help output
description: CLI email tool search command documentation
resource: agentmemory://observation/obs_mxwf61ut_50c0e863a747
tags: ["himalaya CLI email client", "email envelope search query DSL", "terminal command help", "commandrun"]
timestamp: 2026-12-20T22:30:21.413045+00:00
source: agentmemory
session_id: local-f92e48b592dac3eaa02379ec969d357e641f770e19293a5a1a4c3117c7f88d56
importance: 3
confidence: 1
---
# Summary

Retrieved help documentation for the himalaya envelope search command to understand the query DSL syntax for filtering email envelopes. The command executed successfully and returned details about search conditions, logical operators, sorting, and available CLI options. This information is useful for implementing email search functionality in the himalaya CLI email client.

## Facts
- Executed command: /opt/homebrew/bin/himalaya envelope search --help 2>&1 | head -50
- Exit code: 0, status: ok, no errors
- Search DSL supports conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Logical operators: and, or, not; grouping with parentheses
- Sorting: order by <date|from|to|subject> [asc|desc]
- Options include: -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient, --has-attachment, -c/--config
- Default page size is 25; default page is 1
- Task ID: cron:4146a8cc1cca:056e297f4f5e4fa9b0778be83eb7f889

## Concepts
- himalaya CLI email client
- email envelope search query DSL
- terminal command help

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
