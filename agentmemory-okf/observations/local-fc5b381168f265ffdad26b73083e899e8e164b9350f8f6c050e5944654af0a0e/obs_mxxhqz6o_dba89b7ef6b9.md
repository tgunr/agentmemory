---
type: CommandRun
title: Himalaya email search query parsing error
description: Terminal command failed to parse date filter with page-size flag
resource: agentmemory://observation/obs_mxxhqz6o_dba89b7ef6b9
tags: ["himalaya CLI", "email search query parsing", "command-line argument handling", "commandrun"]
timestamp: 2026-12-21T16:30:23.136966+00:00
source: agentmemory
session_id: local-fc5b381168f265ffdad26b73083e899e8e164b9350f8f6c050e5944654af0a0e
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to search emails using himalaya CLI with a date filter and page-size option combined in the query argument. The himalaya query parser rejected the input because `--page-size` is not valid within the search query string and must be separated or used as a standalone flag. The command completed with exit code 0 but produced a parsing error in stdout.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default "after 2026-12-19" --page-size 60 2>&1 | head -80
- Error: cannot parse search emails query `after 2026-12-19 --page-size 60`
- Himalaya query parser rejects `--page-size` inside search query string
- Parser expects `and`, `or`, or end of input after date filter
- Tool execution: ok, exit_code: 0, duration: 925ms
- Task ID: cron:4146a8cc1cca:f2a7f32a04c94fe7a05bf4d951f70e4a

## Concepts
- himalaya CLI
- email search query parsing
- command-line argument handling

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
