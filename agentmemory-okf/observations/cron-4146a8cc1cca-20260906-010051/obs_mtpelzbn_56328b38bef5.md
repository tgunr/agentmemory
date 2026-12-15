---
type: CommandRun
title: Failed Himalaya email search
description: Attempted to list all envelopes for a specific date
resource: agentmemory://observation/obs_mtpelzbn_56328b38bef5
tags: ["CLI query syntax", "himalaya email client", "email filtering", "commandrun"]
timestamp: 2026-09-06T06:01:32.428556+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_010051
importance: 2
confidence: 1
---
# Summary

The attempt to list all email envelopes for 2026-09-06 via the himalaya CLI failed due to an invalid query syntax. The --all flag was incorrectly placed within the search query string.

## Facts
- Command used: himalaya envelope list --account default --all date 2026-09-06
- Error: The query parser failed because --all is not a valid search operator
- Valid search operators include: not, date, before, after, from, to, subject, body, flag

## Concepts
- CLI query syntax
- himalaya email client
- email filtering

_Importance: 2 · Confidence: 1_
