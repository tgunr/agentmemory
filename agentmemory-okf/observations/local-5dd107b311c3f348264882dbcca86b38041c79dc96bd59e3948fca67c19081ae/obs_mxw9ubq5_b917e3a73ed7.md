---
type: CommandRun
title: Himalaya email search for SubQ/Subquadratic messages
description: Searched default and gmail accounts via himalaya CLI
resource: agentmemory://observation/obs_mxw9ubq5_b917e3a73ed7
tags: ["himalaya CLI", "email envelope search", "IMAP account search", "commandrun"]
timestamp: 2026-12-20T20:01:16.253581+00:00
source: agentmemory
session_id: local-5dd107b311c3f348264882dbcca86b38041c79dc96bd59e3948fca67c19081ae
importance: 3
confidence: 1
---
# Summary

A terminal command searched two himalaya email accounts for messages from subq or subquadratic. The default account found two relevant emails about SubQ Savant from mid-December 2026, while the gmail account had no matches. This was a routine information retrieval operation with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default -s 20 "from subq or from subquadratic"; then same for gmail account
- Default account returned 2 emails: ID 368927 from Evan Brady (Subject: SubQ Savant is FREE for a few more days, 2026-12-15), ID 369752 from Subquadratic (Subject: SubQ free trial ends Sunday, 2026-12-19)
- Gmail account search returned empty results
- Exit code 0, status ok, duration 1756ms

## Concepts
- himalaya CLI
- email envelope search
- IMAP account search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
