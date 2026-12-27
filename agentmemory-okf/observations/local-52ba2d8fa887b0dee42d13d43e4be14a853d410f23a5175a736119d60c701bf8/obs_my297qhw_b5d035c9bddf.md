---
type: CommandRun
title: himalaya email search failed with invalid query `unread`
description: Searched unread emails on default and gmail accounts via terminal
resource: agentmemory://observation/obs_my297qhw_b5d035c9bddf
tags: ["himalaya CLI email search", "email query syntax", "commandrun"]
timestamp: 2026-12-25T00:30:19.364755+00:00
source: agentmemory
session_id: local-52ba2d8fa887b0dee42d13d43e4be14a853d410f23a5175a736119d60c701bf8
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to search for unread emails using himalaya on two accounts (default and gmail), but the query term `unread` is not supported by himalaya's query parser. The command returned parse errors for both accounts, though the tool execution itself succeeded with exit code 0. The user needs to use a supported query term like `flag` instead of `unread`.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default -- unread and same for account gmail
- Error: cannot parse search emails query `unread`
- Himalaya expects query terms: not, date, after, from, to, subject, body, flag, or nested filter
- Both account searches returned the same parse error
- Exit code: 0, duration: 1203ms, is_error: false

## Concepts
- himalaya CLI email search
- email query syntax

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
