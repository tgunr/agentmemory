---
type: CommandRun
title: himalaya envelope search --help output captured
description: Ran /opt/homebrew/bin/himalaya envelope search --help to inspect CLI syntax
resource: agentmemory://observation/obs_mxvy1qe5_ba13e3191ceb
tags: ["email client CLI", "query DSL", "IMAP", "JMAP", "himalaya", "commandrun"]
timestamp: 2026-12-20T14:31:06.460135+00:00
source: agentmemory
session_id: local-a8b4f9810215b0cd33a85f87c8d911d8183a575c09a688cc92f58e79a9cda045
importance: 4
confidence: 1
---
# Summary

Retrieved the help text for the himalaya email client's envelope search subcommand to understand its query DSL and available options. This documents how to filter and sort email envelopes across IMAP, JMAP, and other backends using a shared query syntax.

## Facts
- Command: himalaya envelope search [OPTIONS] [QUERY]...
- Query DSL supports conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Logical operators: and, or, not; grouping with parentheses; sort with order by date|from|to|subject [asc|desc]
- Options include -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25), -w/--max-width, -r/--recipient, --has-attachment, -c/--config, -a/--account, -b/--backend, --json, --log-level
- Backend possible values: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp
- Config can be overridden via -c/--config or HIMALAYA_CONFIG env var; multiple paths delimited by :
- Exit code 0; help text retrieved successfully

## Concepts
- email client CLI
- query DSL
- IMAP
- JMAP
- himalaya

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
