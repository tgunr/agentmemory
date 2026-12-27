---
type: CommandRun
title: Himalaya email search query failed due to parse error
description: Searched default and gmail accounts for urgent/deadline emails after 2026-12-21
resource: agentmemory://observation/obs_my20nym3_b97899ab11f2
tags: ["himalaya CLI", "email search", "IMAP query parsing", "commandrun"]
timestamp: 2026-12-24T20:30:59.835149+00:00
source: agentmemory
session_id: local-f229834ea438c3b3c61e650b9650635f0b58d1aa23b7789066f9c01d637521ed
importance: 4
confidence: 1
---
# Summary

A shell loop attempted to search two email accounts via himalaya for messages with urgent or deadline-related subjects after 2026-12-21. The himalaya query parser rejected the query because quoted subject phrases containing spaces are not supported in the expected syntax, causing both account searches to fail with the same parse error.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya envelope search on accounts "default" and "gmail"
- Query: after 2026-12-21 and (subject deadline or subject urgent or subject expires or subject 'action required' or subject invoice or subject 'past due')
- Both accounts returned identical parse error: found 'r' expected space between filters, `and`, `or`, or nested filter closing ')'
- Error caused by spaces inside quoted subject values ('action required', 'past due') in himalaya query syntax
- Command exit code: 0, duration: 1683ms, is_error: false at wrapper level

## Concepts
- himalaya CLI
- email search
- IMAP query parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
