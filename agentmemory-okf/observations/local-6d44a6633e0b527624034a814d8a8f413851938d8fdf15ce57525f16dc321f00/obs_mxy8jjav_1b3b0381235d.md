---
type: CommandRun
title: himalaya email search query parse error
description: cron task searching Gmail after 2026-12-20
resource: agentmemory://observation/obs_mxy8jjav_1b3b0381235d
tags: ["himalaya CLI", "email search query syntax", "cron task", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-22T05:00:25.591379+00:00
source: agentmemory
session_id: local-6d44a6633e0b527624034a814d8a8f413851938d8fdf15ce57525f16dc321f00
importance: 4
confidence: 1
---
# Summary

A cron task invoked the himalaya CLI to search Gmail envelopes after 2026-12-20 with page size 60. himalaya rejected the query because `--page-size` was placed directly after the date filter without a separating keyword. The underlying shell still exited 0, so the tool call reported success despite the application-level parse error.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope search --account gmail after 2026-12-20 --page-size 60 2>&1 | head -70
- himalaya error: cannot parse search emails query `after 2026-12-20 --page-size 60`
- himalaya expects a space, `and`, `or`, or end of input before `--page-size`
- Shell exit_code: 0; tool status: ok, is_error: false
- task_id: cron:4146a8cc1cca:44718c7c02c64950b9814d3b39d77e00; tool_call_id: call_675d533f935a28cd6015ef13

## Concepts
- himalaya CLI
- email search query syntax
- cron task
- command-line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
