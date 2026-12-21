---
type: CommandRun
title: himalaya envelope list fails with unexpected argument error
description: Terminal command executed on 2026-12-21
resource: agentmemory://observation/obs_mxwidqzy_726e6da8cade
tags: ["CLI argument parsing", "himalaya email client", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T00:00:19.438740+00:00
source: agentmemory
session_id: local-4765a514ca61d4ba8eed24722c8ab563f8c35d6abe145d9f854865a3f046f708
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list email envelopes using himalaya for date 2026-12-20, but the CLI rejected 'date' as an unexpected argument. Despite the error message, the command reported exit code 0 and status ok, suggesting inconsistent error handling or exit code propagation in the tool wrapper.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60 date 2026-12-20 2>&1 | tail -60
- Tool output: error: unexpected argument 'date' found
- Exit code: 0, status: ok, is_error: false
- Task ID: cron:4146a8cc1cca:508608e10dde40638b524ef6505b1b36
- Duration: 253ms

## Concepts
- CLI argument parsing
- himalaya email client
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
