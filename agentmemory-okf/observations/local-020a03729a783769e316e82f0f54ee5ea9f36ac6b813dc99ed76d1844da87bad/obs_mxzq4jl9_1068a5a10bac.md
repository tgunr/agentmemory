---
type: CommandRun
title: himalaya envelope list rejected invalid 'after' argument
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_mxzq4jl9_1068a5a10bac
tags: ["himalaya CLI", "email envelope list", "command-line argument validation", "commandrun"]
timestamp: 2026-12-23T06:00:25.389783+00:00
source: agentmemory
session_id: local-020a03729a783769e316e82f0f54ee5ea9f36ac6b813dc99ed76d1844da87bad
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list email envelopes with himalaya using an 'after 2026-12-21' date filter. The command failed because himalaya's envelope list subcommand does not accept 'after' as a positional argument, producing a usage error instead of envelope output.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -s 100 after 2026-12-21 2&>1 | head -60
- Error: unexpected argument 'after' found; himalaya envelope list does not accept positional date filters
- Exit code: 0, status: ok, is_error: false, duration: 211ms
- Task ID: cron:4146a8cc1cca:be83e34c88484ea09a5752068fc87211

## Concepts
- himalaya CLI
- email envelope list
- command-line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
