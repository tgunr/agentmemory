---
type: CommandRun
title: Himalaya email search failed
description: Attempted to list emails via terminal command
resource: agentmemory://observation/obs_mtsdu484_3873beda7082
tags: ["CLI query syntax", "himalaya email client", "command line error parsing", "commandrun"]
timestamp: 2026-09-08T08:03:10.942052+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_030030
importance: 2
confidence: 1
---
# Summary

The attempt to filter emails using the himalaya CLI failed because the search query syntax is invalid. The parser does not recognize the '-p 2' flag within the email search query parameters.

## Facts
- Command: himalaya envelope list --account default -f inbox -- -p 2 'date 2026-09-08'
- Error: Parser failed on the query `-p 2 date 2026-09-08`
- Expected keywords: not, date, before, after, from, to, subject, body, flag

## Concepts
- CLI query syntax
- himalaya email client
- command line error parsing

_Importance: 2 · Confidence: 1_
