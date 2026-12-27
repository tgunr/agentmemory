---
type: CommandRun
title: himalaya envelope search CLI help retrieved
description: Inspected search query DSL for himalaya email client
resource: agentmemory://observation/obs_my1yhu3f_51983fde02b9
tags: ["himalaya CLI", "email search DSL", "envelope search", "commandrun"]
timestamp: 2026-12-24T19:30:14.811246+00:00
source: agentmemory
session_id: local-1088f65352c9a7ed863383281a663aaa80a36bd640233ae92683d9089e20f1a7
importance: 2
confidence: 1
---
# Summary

Ran himalaya envelope search --help to understand the email search query DSL. The CLI supports date/text filters, boolean combinators, sorting, mailbox selection, and pagination.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help
- Exit code 0, no error
- Search supports conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Conditions combine with and/or/not and parentheses grouping
- Sorting via "order by date|from|to|subject asc|desc"
- Options: -m/--mailbox for mailbox name, -p/--page for pagination (default 1), -s/--page-size
- Trailing positional accepts filter and/or sort clause targeting Date header or case-insensitive substring matching

## Concepts
- himalaya CLI
- email search DSL
- envelope search

_Importance: 2 · Confidence: 1_
