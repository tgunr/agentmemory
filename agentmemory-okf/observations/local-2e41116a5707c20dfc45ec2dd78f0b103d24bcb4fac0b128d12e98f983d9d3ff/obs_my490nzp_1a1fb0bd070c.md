---
type: CommandRun
title: Himalaya envelope CLI help inspection
description: Checked envelope list and search command options via terminal
resource: agentmemory://observation/obs_my490nzp_1a1fb0bd070c
tags: ["himalaya CLI", "email envelope management", "search query DSL", "命令行界面", "commandrun"]
timestamp: 2026-12-26T10:00:21.877426+00:00
source: agentmemory
session_id: local-2e41116a5707c20dfc45ec2dd78f0b103d24bcb4fac0b128d12e98f983d9d3ff
importance: 3
confidence: 1
---
# Summary

The agent inspected the himalaya CLI help for the envelope list and search subcommands to understand available options and the shared search query DSL syntax. This information supports email automation or integration tasks involving the himalaya email client. No modifications were made; it was a read-only help inspection.

## Facts
- Tool: terminal via post_tool_call hook; status: ok, exit_code: 0
- Command ran: /opt/homebrew/bin/himalaya envelope list --help and envelope search --help
- Duration: 329 ms; binary path: /opt/homebrew/bin/himalaya
- Envelope list options: --mailbox, --page, --page-size, --max-width, --recipient, --has-attachment, --config
- Envelope search options include QUERY arguments with conditions: date, after, from, to, subject, body, flag; boolean operators and/or/not; order by date|from|to|subject [asc|desc]
- Default page size is 25 when config envelope.list.page-size is unset

## Concepts
- himalaya CLI
- email envelope management
- search query DSL
- 命令行界面

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
