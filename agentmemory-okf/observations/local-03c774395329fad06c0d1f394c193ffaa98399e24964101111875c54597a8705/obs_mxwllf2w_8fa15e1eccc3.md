---
type: CommandRun
title: himalaya envelope search help captured via terminal
description: Terminal command executed successfully with exit code 0
resource: agentmemory://observation/obs_mxwllf2w_8fa15e1eccc3
tags: ["himalaya email client", "envelope search", "query DSL", "command-line interface", "commandrun"]
timestamp: 2026-12-21T01:30:16.088359+00:00
source: agentmemory
session_id: local-03c774395329fad06c0d1f394c193ffaa98399e24964101111875c54597a8705
importance: 3
confidence: 1
---
# Summary

A terminal command was run to display the help text for the `himalaya envelope search` subcommand. The command succeeded and revealed that himalaya is an email client with a shared search query DSL supporting filter conditions, boolean operators, sorting, and pagination options for envelope search operations.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope search --help 2&gt;1 | sed -n '1,60p'
- Exit code: 0, duration: 250ms, status: ok
- Task ID: cron:4146a8cc1cca:4b966ff24dd14d2babf3cdf27d7ff003
- Query DSL supports conditions: date, after, from, to, subject, body, flag
- Query operators include and, or, not, parentheses; sort via "order by date|from|to|subject [asc|desc]"
- Options include --mailbox, --page, --page-size, --max-width, --recipient, --has-attachment, --config, --account

## Concepts
- himalaya email client
- envelope search
- query DSL
- command-line interface

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
