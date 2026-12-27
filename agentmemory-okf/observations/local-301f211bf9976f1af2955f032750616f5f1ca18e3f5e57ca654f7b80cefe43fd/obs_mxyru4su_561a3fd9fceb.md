---
type: CommandRun
title: himalaya envelope list fails with unexpected argument 'after'
description: post_tool_call hook output showing CLI error
resource: agentmemory://observation/obs_mxyru4su_561a3fd9fceb
tags: ["CLI command argument parsing", "himalaya email client", "commandrun"]
timestamp: 2026-12-22T14:00:32.718364+00:00
source: agentmemory
session_id: local-301f211bf9976f1af2955f032750616f5f1ca18e3f5e57ca654f7b80cefe43fd
importance: 3
confidence: 1
---
# Summary

The himalaya CLI envelope list command was invoked with a positional 'after 2026-12-20' argument to filter envelopes by date, but the CLI rejected it because 'after' is not a recognized argument. The command only accepts OPTIONS, so the date filtering approach needs to be revised.

## Facts
- Command: himalaya envelope list --account default --page-size 20 after 2026-12-20
- Error message: error: unexpected argument 'after' found
- Exit code: 2, duration: 78ms
- Task ID: cron:a9b330e497a5:4cf19a76c317435c8b99f6b4851fbc1c
- Tool call ID: call_203907c8ace940c6adbfcd38ed562b6a

## Concepts
- CLI command argument parsing
- himalaya email client

## Files
- `terminal`

_Importance: 3 · Confidence: 1_
