---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list emails for a specific date using the Himalaya CLI
resource: agentmemory://observation/obs_mtwzvrfd_0b6331e92f17
tags: ["CLI syntax error", "Himalaya CLI", "email search query", "commandrun"]
timestamp: 2026-09-11T13:31:23.925401+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_083053
importance: 2
confidence: 1
---
# Summary

The attempt to list email envelopes for 2026-09-11 via the Himalaya CLI failed due to a syntax error in the query string. The CLI's parser misinterpreted the output format flag as part of the search criteria.

## Facts
- Command used: `himalaya envelope list --account default date 2026-09-11 -o json`
- Error: Syntax error in the search query. The CLI expected 'and', 'or', or end of input after the date.
- The `-o json` flag was incorrectly interpreted as part of the email search query rather than a CLI argument.

## Concepts
- CLI syntax error
- Himalaya CLI
- email search query

_Importance: 2 · Confidence: 1_
