---
type: CommandRun
title: Himalaya envelope list failed: invalid query syntax for 'eufy'
description: Attempting to search emails for eufy via himalaya CLI
resource: agentmemory://observation/obs_mtk87qna_d4652fe30d64
tags: ["himalaya CLI", "email search query syntax", "command-line email client", "commandrun"]
timestamp: 2026-09-02T15:03:39.425540+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 2
confidence: 1
---
# Summary

An attempt to list emails matching "eufy" using the himalaya CLI failed because the bare search term is not valid query syntax. The CLI expects structured filters such as subject, body, from, to, date, or flag instead of a free-text token.

## Facts
- Command: himalaya envelope list --account default eufy
- Error: cannot parse search emails query `eufy`
- himalaya requires query keywords: not, date, before, after, from, to, subject, body, flag, or nested filter
- Process exited with code 0 despite printing the parse error

## Concepts
- himalaya CLI
- email search query syntax
- command-line email client

_Importance: 2 · Confidence: 1_
