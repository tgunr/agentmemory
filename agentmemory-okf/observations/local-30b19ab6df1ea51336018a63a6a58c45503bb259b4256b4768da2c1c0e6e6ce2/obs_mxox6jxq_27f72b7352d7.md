---
type: CommandRun
title: Himalaya envelope search failed
description: Terminal command error during email search
resource: agentmemory://observation/obs_mxox6jxq_27f72b7352d7
tags: ["CLI argument parsing", "himalaya cli", "command line error", "commandrun"]
timestamp: 2026-12-15T16:32:28.526706+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 4
confidence: 1
---
# Summary

An attempt to search for emails using the Himalaya CLI failed because the command-line arguments were incorrectly interpreted as the search query itself. The parser expected search filters (e.g., subject, body, date) rather than CLI flags at that position.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default --date 2026-12-14 --limit 50
- Error: cannot parse search emails query
- The parser failed at the '-' character in the date flag, expecting keywords like 'date', 'after', 'from', etc.
- Exit code: 1

## Concepts
- CLI argument parsing
- himalaya cli
- command line error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
