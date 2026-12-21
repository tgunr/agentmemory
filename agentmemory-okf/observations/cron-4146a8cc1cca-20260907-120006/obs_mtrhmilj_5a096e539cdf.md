---
type: Error
title: himalaya envelope thread rejects raw message ID 112100
description: Command syntax failure: positional numeric ID parsed as a search query
resource: agentmemory://observation/obs_mtrhmilj_5a096e539cdf
tags: ["himalaya CLI", "email thread retrieval", "search email query syntax", "CLI argument parsing error", "邮件搜索查询语法", "error"]
timestamp: 2026-09-07T17:01:28.609599+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_120006
importance: 2
confidence: 1
---
# Summary

The agent attempted to view the email thread for message ID 112100 using himalaya with the default account, but himalaya's `envelope thread` subcommand does not accept a bare numeric ID — the positional argument is parsed as a search query expression. The command therefore failed, revealing that message IDs must be supplied in a form himalaya recognizes (e.g., via a filter or the correct ID flag/syntax) before thread retrieval can succeed.

## Facts
- Command run: himalaya envelope thread --account default 112100 2>&1 | grep -v "^20[0-9][0-9]-"
- Error: cannot parse search emails query `112100`
- Parser expected one of: not, date, before, after, from, to, subject, body, flag, or a nested filter
- Reported exit_code is 0, but stderr contained the parse error (captured via 2>&1)
- Account used: default; message ID targeted: 112100

## Concepts
- himalaya CLI
- email thread retrieval
- search email query syntax
- CLI argument parsing error
- 邮件搜索查询语法

_Importance: 2 · Confidence: 1_
