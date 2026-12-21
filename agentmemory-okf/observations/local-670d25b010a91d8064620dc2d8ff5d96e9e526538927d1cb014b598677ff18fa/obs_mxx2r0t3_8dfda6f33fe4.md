---
type: CommandRun
title: himalaya email search query parse error
description: Terminal command failed with exit code 1 due to invalid query syntax
resource: agentmemory://observation/obs_mxx2r0t3_8dfda6f33fe4
tags: ["CLI command parsing", "himalaya email client", "query syntax validation", "commandrun"]
timestamp: 2026-12-21T09:30:30.999541+00:00
source: agentmemory
session_id: local-670d25b010a91d8064620dc2d8ff5d96e9e526538927d1cb014b598677ff18fa
importance: 3
confidence: 1
---
# Summary

A terminal command using the himalaya CLI to search Gmail envelopes failed because the query string was malformed. The `--page-size` argument followed the date filter without a separating space or logical operator, causing a parse error before the flag. The command exited with code 1 after 990ms.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail date 2026-12-20 --page-size 60
- Error: cannot parse search emails query `date 2026-12-20 --page-size 60`
- Parse error at query position 17: found '-' expected space between filters, `and`, `or`, or end of input
- Exit code: 1, duration: 990ms, is_error: true
- Account: gmail, date filter: 2026-12-20

## Concepts
- CLI command parsing
- himalaya email client
- query syntax validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
