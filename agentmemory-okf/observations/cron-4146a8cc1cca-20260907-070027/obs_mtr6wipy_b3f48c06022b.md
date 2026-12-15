---
type: CommandRun
title: Failed email search with himalaya
description: Attempting to list envelopes within a specific time range
resource: agentmemory://observation/obs_mtr6wipy_b3f48c06022b
tags: ["CLI query syntax", "himalaya email client", "date range filtering", "commandrun"]
timestamp: 2026-09-07T12:01:19.544101+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_070027
importance: 2
confidence: 1
---
# Summary

The attempt to list email envelopes for a specific time window failed because the search query syntax is unsupported by the himalaya CLI. The parser expected a different operator or format instead of the 'and' keyword.

## Facts
- Command used: himalaya envelope list --account default
- Query syntax error: `after 2026-09-07T07:31 and before 2026-09-07T12:01`
- Parser failed at the 'and' keyword, indicating invalid query structure

## Concepts
- CLI query syntax
- himalaya email client
- date range filtering

_Importance: 2 · Confidence: 1_
