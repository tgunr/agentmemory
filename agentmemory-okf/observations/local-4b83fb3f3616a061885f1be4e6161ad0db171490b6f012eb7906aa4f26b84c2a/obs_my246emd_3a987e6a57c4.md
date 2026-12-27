---
type: CommandRun
title: Himalaya email search query syntax error
description: Failed to parse 'unread and date 2026-12-23' against INBOX
resource: agentmemory://observation/obs_my246emd_3a987e6a57c4
tags: ["himalaya CLI", "email search query syntax", "IMAP search", "commandrun"]
timestamp: 2026-12-24T22:09:19.237094+00:00
source: agentmemory
session_id: local-4b83fb3f3616a061885f1be4e6161ad0db171490b6f012eb7906aa4f26b84c2a
importance: 3
confidence: 1
---
# Summary

The agent attempted to search for unread emails dated 2026-12-23 using himalaya's envelope search, but the query failed to parse because 'unread' is not a supported keyword. No results were returned, and the search must be rewritten using supported operators like 'date' or 'after'.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default -m INBOX --page-size 100 'unread and date 2026-12-23'
- Error: cannot parse search emails query; 'unread' is not a valid keyword
- Valid keywords per himalaya: not, date, after, from, to, subject, body, flag, nested filter
- Target date: 2026-12-23; mailbox: INBOX; account: default
- Tool exit code 0, hook status ok (no tool-level error)

## Concepts
- himalaya CLI
- email search query syntax
- IMAP search

_Importance: 3 · Confidence: 1_
