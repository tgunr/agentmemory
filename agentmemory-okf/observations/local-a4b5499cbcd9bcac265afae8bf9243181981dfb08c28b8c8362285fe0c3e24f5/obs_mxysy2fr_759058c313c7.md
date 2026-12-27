---
type: CommandRun
title: Himalaya email search query syntax error
description: Terminal command parsing date range filter failed
resource: agentmemory://observation/obs_mxysy2fr_759058c313c7
tags: ["Himalaya CLI", "email search query syntax", "command-line email client", "commandrun"]
timestamp: 2026-12-22T14:31:35.895857+00:00
source: agentmemory
session_id: local-a4b5499cbcd9bcac265afae8bf9243181981dfb08c28b8c8362285fe0c3e24f5
importance: 3
confidence: 1
---
# Summary

A terminal command searched emails via Himalaya CLI for messages between 2026-12-20 and 2026-12-21, but the query was rejected because Himalaya requires `and` or `or` operators between filters instead of space-separated terms. Although himalaya returned a parse error, the terminal call itself exited with code 0 and was reported as successful.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --page-size 20 "after 2026-12-20 before 2026-12-21" 2>&1 | head -30
- Himalaya error: cannot parse search emails query `after 2026-12-20 before 2026-12-21`
- Parse error at query:1:18: found 'b' expected space between filters, `and`, `or`, or end of input
- Terminal exit code: 0; is_error: false; status: ok
- Attempted date range: after 2026-12-20 before 2026-12-21

## Concepts
- Himalaya CLI
- email search query syntax
- command-line email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
