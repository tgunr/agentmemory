---
type: CommandRun
title: Himalaya email query failure
description: Attempting to list inbox envelopes after a specific timestamp
resource: agentmemory://observation/obs_mtpiv3ij_f6f4b6040313
tags: ["CLI syntax error", "email search query", "himalaya CLI", "commandrun"]
timestamp: 2026-09-06T08:00:36.232198+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_030008
importance: 3
confidence: 1
---
# Summary

The attempt to fetch recent emails using the himalaya CLI failed due to a syntax error in the search query. The parser expects a backslash or different formatting for the timestamp provided in the 'after' clause.

## Facts
- Command executed: himalaya envelope list --account default --folder INBOX after "2026-09-06T06:01:41Z"
- Error: syntax error in search query
- Parser error: "found end of input expected backslash" at the end of the timestamp string

## Concepts
- CLI syntax error
- email search query
- himalaya CLI

_Importance: 3 · Confidence: 1_
