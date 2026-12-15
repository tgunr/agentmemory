---
type: CommandRun
title: Attempted list envelopes via himalaya CLI
description: Querying email envelopes for a specific date
resource: agentmemory://observation/obs_mtw4tnug_1179a1bd2279
tags: ["CLI parsing error", "email envelope management", "himalaya CLI", "commandrun"]
timestamp: 2026-09-10T23:01:57.873195+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_180043
importance: 3
confidence: 1
---
# Summary

An attempt was made to list email envelopes for the date 2026-09-10 using the himalaya CLI. The command failed because the search query syntax provided to the envelope list tool was not recognized by the parser.

## Facts
- The command `himalaya envelope list --account default date 2026-09-10 -p 1` failed due to a parsing error.
- The error message indicates the query `date 2026-09-10 -p 1` is invalid.
- The fallback total count check returned 13 lines.

## Concepts
- CLI parsing error
- email envelope management
- himalaya CLI

_Importance: 3 · Confidence: 1_
