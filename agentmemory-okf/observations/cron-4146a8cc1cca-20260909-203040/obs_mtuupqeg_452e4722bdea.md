---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list emails with date filter
resource: agentmemory://observation/obs_mtuupqeg_452e4722bdea
tags: ["CLI query syntax", "email search query", "himalaya CLI", "commandrun"]
timestamp: 2026-09-10T01:31:12.225954+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_203040
importance: 2
confidence: 1
---
# Summary

The user attempted to list envelopes using a date filter and a limit flag via the himalaya CLI. The command failed because the search query syntax was invalid, specifically regarding how the limit flag interacts with the search string.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-10 -s 50
- Error: query parser failed at "-s 50"
- Parser expected 'and', 'or', or end of input after the date

## Concepts
- CLI query syntax
- email search query
- himalaya CLI

_Importance: 2 · Confidence: 1_
