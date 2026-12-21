---
type: CommandRun
title: himalaya envelope search failed on date query parse
description: Terminal command exited with code 1 while searching emails by date
resource: agentmemory://observation/obs_mxx2qzzo_d5183c2371e8
tags: ["himalaya CLI", "email search query syntax", "terminal command error", "commandrun"]
timestamp: 2026-12-21T09:30:29.940476+00:00
source: agentmemory
session_id: local-670d25b010a91d8064620dc2d8ff5d96e9e526538927d1cb014b598677ff18fa
importance: 3
confidence: 1
---
# Summary

A himalaya CLI envelope search for date 2026-12-20 with --page-size 60 failed because the query parser rejected the flag following the date value. Himalaya's search syntax requires spaces, `and`/`or` operators, or end of input between filters rather than a bare flag after a date. The command returned exit code 1 after 953 ms and retrieved no emails.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default date 2026-12-20 --page-size 60
- Error: cannot parse search emails query `date 2026-12-20 --page-size 60` — found '-' expected space between filters, `and`, `or`, or end of input
- Exit code: 1; duration: 953 ms; tool: terminal
- Task ID: cron:4146a8cc1cca:a7080c9253f94a86b07240b8396f31f4; tool call ID: call_3c90f84823bad7253b465755

## Concepts
- himalaya CLI
- email search query syntax
- terminal command error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
