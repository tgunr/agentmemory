---
type: CommandRun
title: himalaya email search fails due to flag parsing
description: Terminal command execution showing himalaya CLI argument parsing error
resource: agentmemory://observation/obs_my40gmfr_211de475013b
tags: ["CLI argument parsing", "himalaya email client", "shell command execution", "commandrun"]
timestamp: 2026-12-26T06:00:49.815253+00:00
source: agentmemory
session_id: local-3f3c00f57143fcc65794348ee5c91f1d2edb6d0269e0ab5d6b56de1d6c56c20c
importance: 4
confidence: 1
---
# Summary

A terminal command using the himalaya email CLI failed because the --page-size flag was embedded in the search query string. The CLI parser interpreted "after 2026-12-24 --page-size 200" as a single query and rejected the hyphen in --page-size as invalid syntax. Despite the error output, the shell command exited with code 0.

## Facts
- Tool: terminal running /opt/homebrew/bin/himalaya envelope search --account default
- Command searched emails after 2026-12-24 with --page-size 200 flag
- Error: cannot parse search emails query `after 2026-12-24 --page-size 200`
- Himalaya CLI treats --page-size as part of query, not a separate flag; expected space between filters, `and`, `or`, or end of input
- Process exited with code 0 despite the error message
- Duration: 1540ms, task_id: cron:4146a8cc1cca:585f2e192d0f4a4bb6eebe12b92f357f

## Concepts
- CLI argument parsing
- himalaya email client
- shell command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
