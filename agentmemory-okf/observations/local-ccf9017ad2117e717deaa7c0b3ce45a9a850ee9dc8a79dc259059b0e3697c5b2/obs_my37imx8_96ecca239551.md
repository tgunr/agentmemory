---
type: CommandRun
title: Explored himalaya envelope CLI help output
description: Ran help commands for himalaya envelope list and envelope search subcommands
resource: agentmemory://observation/obs_my37imx8_96ecca239551
tags: ["CLI help exploration", "email envelope querying", "himalaya email client", "query DSL", "commandrun"]
timestamp: 2026-12-25T16:30:34.892431+00:00
source: agentmemory
session_id: local-ccf9017ad2117e717deaa7c0b3ce45a9a850ee9dc8a79dc259059b0e3697c5b2
importance: 3
confidence: 1
---
# Summary

The agent inspected the himalaya email CLI's envelope subcommand help to understand available flags and the search query DSL. This reveals how envelope listing and searching work across multiple email backends (IMAP, JMAP, Gmail, etc.) and what query syntax is available for filtering and sorting emails.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --help (lines 40-90) and himalaya envelope search --help (lines 1-40)
- envelope list supports flags: --account, --backend, --json, --log-level/--log, --log-file
- Backend possible values: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp
- envelope search uses a shared query DSL with conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Search query supports boolean logic (and, or, not), parentheses grouping, and order by sorting on date/from/to/subject
- Search options: --mailbox (alias or backend-native id), --page (default 1), --page-size
- Command completed successfully with status ok and no error message

## Concepts
- CLI help exploration
- email envelope querying
- himalaya email client
- query DSL

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
