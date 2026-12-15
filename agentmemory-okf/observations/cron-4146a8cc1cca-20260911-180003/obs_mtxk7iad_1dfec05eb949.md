---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list email envelopes for a specific date
resource: agentmemory://observation/obs_mtxk7iad_1dfec05eb949
tags: ["CLI syntax error", "himalaya email client", "query parsing", "commandrun"]
timestamp: 2026-09-11T23:00:24.270087+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_180003
importance: 2
confidence: 1
---
# Summary

An attempt to list email envelopes for 2026-09-11 via the himalaya CLI failed due to a syntax error in the query parsing. The CLI is misinterpreting the output flag as part of the search expression.

## Facts
- Command: himalaya envelope list --account default date 2026-09-11 -o json
- Error: parser failed because it interpreted '-o' as part of the search query instead of a flag
- The parser expected 'and', 'or', or end of input after the date

## Concepts
- CLI syntax error
- himalaya email client
- query parsing

_Importance: 2 · Confidence: 1_
