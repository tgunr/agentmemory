---
type: CommandRun
title: Himalaya Gmail search query parsing error
description: Terminal command to search Gmail All Mail failed due to invalid query syntax
resource: agentmemory://observation/obs_mxydxcoe_7212639ef19d
tags: ["himalaya CLI", "Gmail API", "email search query syntax", "command line interface", "commandrun"]
timestamp: 2026-12-22T07:31:08.270886+00:00
source: agentmemory
session_id: local-c7fd17dfa7140096fa8dd9a1bb66cedae0b9e969c9f66aaa7669ec2d066f709a
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to search Gmail All Mail using the himalaya CLI for emails after 2026-12-14 with a 200-character width limit. The command failed because himalaya's query parser rejected `-w 200` as an invalid continuation after the date filter. The error indicates that filters must be separated by `and`, `or`, or end of input, meaning the `-w` flag requires different placement or syntax to work correctly.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail -m "[Gmail]/All Mail" after 2026-12-14 -w 200
- Error: cannot parse search emails query `after 2026-12-14 -w 200`
- Parser error: found '-' expected space between filters, `and`, `or`, or end of input at position 1:18
- The `-w 200` flag was placed after the date filter without a valid separator
- Himalaya suggestion: run with --log-level for more verbose logs
- Reported exit code: 0, duration: 844ms, task context: cron task e3fedb5b40aa409da3a927c9b6062f7e

## Concepts
- himalaya CLI
- Gmail API
- email search query syntax
- command line interface

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
