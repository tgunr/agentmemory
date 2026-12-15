---
type: CommandRun
title: Himalaya CLI envelope list check
description: Attempting to list envelopes in INBOX with search constraints
resource: agentmemory://observation/obs_mtwhnc9k_a3e79f962b2a
tags: ["CLI search syntax", "IMAP protocol", "himalaya envelope list", "commandrun"]
timestamp: 2026-09-11T05:00:57.938642+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_000037
importance: 3
confidence: 1
---
# Summary

The user attempted to list the last 30 emails in the INBOX using the himalaya CLI. The command failed because the search query syntax `folder INBOX -s 30` is invalid according to the tool's parser.

## Facts
- Command: himalaya envelope list --account default folder INBOX -s 30
- Result: Parsing error in the search query
- Error Message: found o expected `from`, or `flag` at position 1:2
- IMAP codec warning: Rectified missing `text` to "..."

## Concepts
- CLI search syntax
- IMAP protocol
- himalaya envelope list

_Importance: 3 · Confidence: 1_
