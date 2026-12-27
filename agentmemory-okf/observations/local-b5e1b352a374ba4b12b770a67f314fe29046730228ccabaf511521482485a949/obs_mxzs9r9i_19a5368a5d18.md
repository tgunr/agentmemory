---
type: CommandRun
title: Explored himalaya envelope list and search help
description: Ran terminal command to view himalaya CLI envelope subcommand help
resource: agentmemory://observation/obs_mxzs9r9i_19a5368a5d18
tags: ["CLI help inspection", "himalaya email client", "query DSL", "command-line options", "commandrun"]
timestamp: 2026-12-23T07:00:27.846638+00:00
source: agentmemory
session_id: local-b5e1b352a374ba4b12b770a67f314fe29046730228ccabaf511521482485a949
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to inspect the help output for himalaya's `envelope list` and `envelope search` subcommands. The command succeeded, revealing CLI options and the shared search query DSL syntax for filtering and sorting email envelopes. This matters for understanding how to query and display email data using the himalaya email client.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --help and envelope search --help via terminal tool
- Command completed successfully with exit code 0 in 284ms
- envelope list options include --mailbox, --page, --page-size (default 25), --max-width, --recipient, --has-attachment, --config
- envelope search query DSL supports conditions: date, after, from, to, subject, body, flag; boolean operators and/or/not; parentheses; order by date|from|to|subject [asc|desc]
- Tool call ID: call_9466dc9439085af4ed5f3906

## Concepts
- CLI help inspection
- himalaya email client
- query DSL
- command-line options

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
