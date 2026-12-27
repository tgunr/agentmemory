---
type: CommandRun
title: Explored himalaya envelope list/search CLI help
description: Ran help output for himalaya email client envelope commands
resource: agentmemory://observation/obs_my3rv5i3_90e22d0cbaea
tags: ["CLI help", "himalaya email client", "envelope list", "envelope search", "query DSL", "commandrun"]
timestamp: 2026-12-26T02:00:11.163771+00:00
source: agentmemory
session_id: local-e89daacb460fdf808e4e49a09a497d7cc8e945647aba607f8bfad90f568128c8
importance: 4
confidence: 1
---
# Summary

The agent executed the himalaya CLI help commands for envelope list and envelope search to gather usage information. This is exploratory research into the email client's CLI options and search query DSL, with no files modified and no errors encountered.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help and envelope search --help, exit code 0
- envelope list options: --mailbox, --page (default 1), --page-size (default 25 fallback), --max-width, --recipient, --has-attachment, --config
- envelope search supports query DSL: conditions date/after/from/to/subject/body/flag, boolean and/or/not, parentheses, order by date|from|to|subject [asc|desc]
- Task ID: cron:4146a8cc1cca:12953196436a437e8ca895a89fa599e0, duration 290 ms, no error

## Concepts
- CLI help
- himalaya email client
- envelope list
- envelope search
- query DSL

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
