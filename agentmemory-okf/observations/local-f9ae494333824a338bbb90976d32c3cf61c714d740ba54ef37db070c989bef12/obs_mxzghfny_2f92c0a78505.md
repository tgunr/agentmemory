---
type: CommandRun
title: himalaya email search fails with invalid query syntax
description: Attempted to search unseen emails across default and gmail accounts
resource: agentmemory://observation/obs_mxzghfny_2f92c0a78505
tags: ["himalaya email client search query syntax", "email envelope search", "commandrun"]
timestamp: 2026-12-23T01:30:30.670220+00:00
source: agentmemory
session_id: local-f9ae494333824a338bbb90976d32c3cf61c714d740ba54ef37db070c989bef12
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to search for unseen emails using himalaya across two email accounts, but failed because himalaya's envelope search does not accept "unseen" as a valid search term. The tool expects specific filter keywords like from, to, subject, body, flag, date, or nested filters instead. This indicates the search query syntax needs to be corrected to use valid himalaya filter expressions.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya envelope search for both default and gmail accounts
- Query used was "unseen --page-size 20" which himalaya cannot parse
- himalaya error: expected `not`, `date`, `after`, `from`, `to`, `subject`, `body`, `flag`, or nested filter
- Same parse error occurred for both account default and gmail
- Exit code was 0 despite the application-level error

## Concepts
- himalaya email client search query syntax
- email envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
