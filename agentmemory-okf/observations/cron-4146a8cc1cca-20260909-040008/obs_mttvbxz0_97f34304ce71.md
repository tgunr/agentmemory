---
type: CommandRun
title: Himalaya CLI query failure
description: Attempting to list email envelopes for a specific date
resource: agentmemory://observation/obs_mttvbxz0_97f34304ce71
tags: ["CLI syntax error", "himalaya CLI", "email envelope query", "commandrun"]
timestamp: 2026-09-09T09:00:42.293456+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_040008
importance: 3
confidence: 1
---
# Summary

The attempt to list email envelopes via the Himalaya CLI failed because the command syntax incorrectly included CLI flags within the search query string. This prevents the retrieval of email metadata for the specified date.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-09 -o json
- Parsing error: The CLI expected 'and', 'or', or end of input after the date
- Error indicates '-o json' was incorrectly interpreted as part of the search query

## Concepts
- CLI syntax error
- himalaya CLI
- email envelope query

_Importance: 3 · Confidence: 1_
