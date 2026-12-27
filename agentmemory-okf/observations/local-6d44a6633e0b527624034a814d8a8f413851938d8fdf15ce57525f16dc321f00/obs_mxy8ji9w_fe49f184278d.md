---
type: CommandRun
title: Himalaya email search query parse error
description: post_tool_call terminal command failed to parse search query
resource: agentmemory://observation/obs_mxy8ji9w_fe49f184278d
tags: ["Himalaya CLI email search", "CLI query syntax parsing", "commandrun"]
timestamp: 2026-12-22T05:00:24.260888+00:00
source: agentmemory
session_id: local-6d44a6633e0b527624034a814d8a8f413851938d8fdf15ce57525f16dc321f00
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to search emails via Himalaya after 2026-12-20 with a page size of 60, but Himalaya rejected `--page-size` as invalid within the search query string. The underlying application returned a query syntax error even though the terminal wrapper reported exit code 0 and no error.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default after 2026-12-20 --page-size 60 2>&1 | head -70
- Himalaya error: cannot parse search emails query `after 2026-12-20 --page-size 60`
- Parse error location: query:1:18, found `-` expected space between filters, `and`, `or`, or end of input
- Terminal exit code: 0, duration: 1411 ms, is_error: false
- Task ID: cron:4146a8cc1cca:44718c7c02c64950b9814d3b39d77e00

## Concepts
- Himalaya CLI email search
- CLI query syntax parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
