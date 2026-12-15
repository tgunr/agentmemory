---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list emails via terminal
resource: agentmemory://observation/obs_mtolo9yr_d2231d9fa8a1
tags: ["CLI syntax error", "email envelope filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-05T16:31:30.672274+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_113036
importance: 2
confidence: 1
---
# Summary

The attempt to list email envelopes for a specific date failed due to a syntax error in the command. The Himalaya CLI misinterpreted the formatting flags as part of the search query string.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-05 --format json
- Error: parsing failure in the search query
- The parser expected 'and', 'or', or end of input at the '--format' position

## Concepts
- CLI syntax error
- email envelope filtering
- himalaya CLI

_Importance: 2 · Confidence: 1_
