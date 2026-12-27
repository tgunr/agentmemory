---
type: CommandRun
title: himalaya envelope list --help output
description: Inspected himalaya CLI envelope list subcommand options via terminal
resource: agentmemory://observation/obs_mxwmpyri_fb62b66a6d39
tags: ["himalaya email CLI", "envelope list command", "CLI help output", "commandrun"]
timestamp: 2026-12-21T02:01:47.838567+00:00
source: agentmemory
session_id: local-3af9fb6bd012f203d43707158429e5be0bdacc05a12c46fe3084557657d4cd3a
importance: 3
confidence: 1
---
# Summary

Ran the himalaya CLI help command for `envelope list` to discover its options and behavior. The command succeeded, showing envelopes are listed for the active account in date-descending order with pagination, mailbox filtering, and width control. This is informational discovery about an email CLI tool's interface.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help 2&>1 | head -30
- Exit code: 0, duration: 233ms, status: ok, no error
- himalaya envelope list lists envelopes for the active account, ordered by date descending
- Options documented: -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient
- Page defaults to 1; default page size is 25 when config is unset
- Task ID: cron:4146a8cc1cca:d9df6dd7dcb64e35acd7497356721119

## Concepts
- himalaya email CLI
- envelope list command
- CLI help output

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
