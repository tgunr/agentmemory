---
type: CommandRun
title: himalaya envelope list help output
description: Ran terminal help command for himalaya email CLI envelope list subcommand
resource: agentmemory://observation/obs_my272iwx_8b16d43d0ac5
tags: ["himalaya", "terminal email client", "CLI help output", "envelope list", "commandrun"]
timestamp: 2026-12-24T23:30:17.025809+00:00
source: agentmemory
session_id: local-34a164184031a42286d9bf35d2d4c3fde906610b11d2ec0a298a7325b75cd601
importance: 3
confidence: 1
---
# Summary

A terminal command was run to display the help output for the himalaya envelope list subcommand. Himalaya is a terminal-based email client, and the output documents options for listing envelopes including mailbox selection, pagination, width control, recipient rendering, attachment flags, and config override. The command completed successfully with exit code 0.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --help 2&>1 | head -40
- Exit code: 0, no error, duration 213ms
- Envelopes are ordered by date descending; use envelope search to filter/sort with shared query DSL
- Options include: --mailbox (-m), --page (-p, default 1), --page-size (-s, hard fallback 25), --max-width (-w), --recipient (-r), --has-attachment, --config (-c)
- --has-attachment populates ATT column but costs extra lookup per envelope, so it is opt-in
- Task ID: cron:4146a8cc1cca:08fab0f730674d7bbccd3a8cce9b2011

## Concepts
- himalaya
- terminal email client
- CLI help output
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
