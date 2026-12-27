---
type: CommandRun
title: himalaya envelope search and list help output
description: Ran himalaya CLI help for envelope search/list subcommands
resource: agentmemory://observation/obs_mxxwqv5c_170aaff446a2
tags: ["CLI help documentation", "email envelope management", "himalaya mail client", "query DSL", "commandrun"]
timestamp: 2026-12-21T23:30:12.144566+00:00
source: agentmemory
session_id: local-78c0f1158d9a4d7e294289aec3bcef30de62f8fd8a8a443998edf147424e8632
importance: 3
confidence: 1
---
# Summary

Ran himalaya CLI help for envelope search and envelope list subcommands to understand their options and query DSL. The output confirms both commands support mailbox selection, pagination, page size, max width, config override, and account override. Search supports filtering by date, sender, recipient, subject, body, and flags with boolean logic and sorting.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --help and envelope list --help
- Command status: ok, no error, duration 267ms
- Task ID: cron:4146a8cc1cca:bad147fc71c3403eaed641c429b913be
- Tool call ID: call_26ec0041695eb634cb355f69
- envelope search supports date/after/from/to/subject/body/flag filters with and/or/not, parentheses, and order by sorting
- envelope list orders by date descending, page size default 25, config value envelope.list.page-size
- Shared options include --mailbox, --page, --page-size, --max-width, --config, --account

## Concepts
- CLI help documentation
- email envelope management
- himalaya mail client
- query DSL

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
