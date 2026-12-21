---
type: CommandRun
title: himalaya envelope list rejected 'date' argument
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxwllbp3_9584f30b1072
tags: ["himalaya CLI", "command line argument error", "email envelope listing", "commandrun"]
timestamp: 2026-12-21T01:30:11.703532+00:00
source: agentmemory
session_id: local-03c774395329fad06c0d1f394c193ffaa98399e24964101111875c54597a8705
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to list himalaya email envelopes for the gmail account using a positional date argument, but himalaya's envelope list subcommand does not accept that argument and returned a usage error. The command was executed as part of a cron task hook.

## Facts
- Tool: terminal; command: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-20 2>&1 | head -60
- Tool output: error: unexpected argument 'date' found; Usage: himalaya envelope list [OPTIONS]
- Exit code: 0; status: ok; is_error: false; duration_ms: 189
- Task ID: cron:4146a8cc1cca:4b966ff24dd14d2babf3cdf27d7ff003

## Concepts
- himalaya CLI
- command line argument error
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
