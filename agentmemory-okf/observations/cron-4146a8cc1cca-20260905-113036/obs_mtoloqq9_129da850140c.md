---
type: CommandRun
title: Failed email search with himalaya
description: Attempted to list envelopes for a specific date using himalaya CLI
resource: agentmemory://observation/obs_mtoloqq9_129da850140c
tags: ["CLI syntax error", "himalaya CLI", "email search query", "commandrun"]
timestamp: 2026-09-05T16:31:52.391295+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_113036
importance: 2
confidence: 1
---
# Summary

The attempt to list email envelopes for 2026-09-05 via the himalaya CLI failed. The parser misidentified the formatting and date flags as part of the search query string, indicating a syntax error in the command construction.

## Facts
- Command used: himalaya envelope list --account default --format json date 2026-09-05
- The CLI failed to parse the query due to incorrect flag/argument ordering
- Error message indicates '--format json date 2026-09-05' is being treated as a single invalid search query

## Concepts
- CLI syntax error
- himalaya CLI
- email search query

_Importance: 2 · Confidence: 1_
