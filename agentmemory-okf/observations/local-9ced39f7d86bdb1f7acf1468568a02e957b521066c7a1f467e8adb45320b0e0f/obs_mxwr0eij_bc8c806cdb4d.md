---
type: CommandRun
title: himalaya unread email search failed on two accounts
description: Terminal command searched default and gmail accounts via himalaya CLI
resource: agentmemory://observation/obs_mxwr0eij_bc8c806cdb4d
tags: ["himalaya email CLI search syntax", "unread email query", "commandrun"]
timestamp: 2026-12-21T04:01:53.275796+00:00
source: agentmemory
session_id: local-9ced39f7d86bdb1f7acf1468568a02e957b521066c7a1f467e8adb45320b0e0f
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list unread emails for the default and gmail accounts using the himalaya CLI, but the query keyword "unread" is not supported by himalaya's search parser. Both accounts failed with the same parse error, suggesting the search syntax needs to use supported flags like `flag` instead of bare keywords.

## Facts
- Command used himalaya envelope search with query "unread" on accounts "default" and "gmail"
- Both accounts returned identical error: cannot parse search query `unread`
- himalaya expects operators: not, date, after, from, to, subject, body, flag, or nested filter
- Tool call status was ok with exit_code 0; himalaya itself emitted the parse error
- Command path: /opt/homebrew/bin/himalaya; output piped through sed and cut

## Concepts
- himalaya email CLI search syntax
- unread email query

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
