---
type: CommandRun
title: himalaya envelope search query parse failure
description: Terminal command searching emails via himalaya CLI
resource: agentmemory://observation/obs_mxzfemy8_ad868f065fda
tags: ["CLI argument parsing", "shell quoting", "himalaya email client", "email search query", "commandrun"]
timestamp: 2026-12-23T01:00:20.528053+00:00
source: agentmemory
session_id: local-868374673dc612e10cce9d05770e7c7fc981a6343f7c29304eade026b229dec8
importance: 3
confidence: 1
---
# Summary

The terminal ran himalaya to search emails for date 2026-12-22 with page-size 60, but the --page-size flag was swallowed into the query string, causing a parse error. The shell quoting likely caused the flag to be interpreted as part of the search query rather than a separate argument. The command completed with exit code 0 despite himalaya reporting an error.

## Facts
- Command: cd ~ && /opt/homebrew/bin/himalaya envelope search --account default "date 2026-12-22" --page-size 60 2&>1 | tail -60
- himalaya error: cannot parse search emails query `date 2026-12-22 --page-size 60`
- Parse error at query:1:17, found '-' expected space between filters, `and`, `or`, or end of input
- Exit code was 0, tool wrapper status ok, is_error false
- Task ID: cron:4146a8cc1cca:190f83664cf2476ba4bb3aeccdbe5a80

## Concepts
- CLI argument parsing
- shell quoting
- himalaya email client
- email search query

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
