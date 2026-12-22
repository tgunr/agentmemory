---
type: CommandRun
title: Himalaya email search parse error: flag inside quoted query
description: Terminal command using himalaya envelope search with date filter and --page-size
resource: agentmemory://observation/obs_mxxzyy1h_2d82fa3e04af
tags: ["himalaya CLI email client", "shell quoting and argument parsing", "commandrun"]
timestamp: 2026-12-22T01:00:27.989462+00:00
source: agentmemory
session_id: local-4437cb398d9e6c0698dc30856f473dff1bf5359f33b58ea4dbbb737751c7d664
importance: 4
confidence: 1
---
# Summary

A terminal command was run to search emails via himalaya's envelope search for date 2026-12-20 with a page size of 60. Although the shell command exited with code 0, himalaya returned a query parse error because `--page-size 60` was placed inside the quoted search query argument, causing the CLI to treat the flag as part of the query syntax rather than a separate option.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default "date 2026-12-20" --page-size 60 2>&1 | head -70
- Tool: terminal, status: ok, duration_ms: 1197, exit_code: 0
- Himalaya error: cannot parse search emails query `date 2026-12-20 --page-size 60`
- Parse error cause: `--page-size` was inside the quoted query string, so himalaya interpreted `--` as unexpected filter separator
- Himalaya suggestion: use space between filters, `and`, `or`, or end of input

## Concepts
- himalaya CLI email client
- shell quoting and argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
