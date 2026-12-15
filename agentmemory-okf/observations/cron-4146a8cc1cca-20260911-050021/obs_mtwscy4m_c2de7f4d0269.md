---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list emails for a specific date in JSON format
resource: agentmemory://observation/obs_mtwscy4m_c2de7f4d0269
tags: ["CLI syntax error", "email search query", "himalaya CLI", "commandrun"]
timestamp: 2026-09-11T10:00:48.836106+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_050021
importance: 3
confidence: 1
---
# Summary

The attempt to list email envelopes for 2026-09-11 using the himalaya CLI failed because the search query syntax is incorrect. The parser interpreted the '-o' flag as part of the search query rather than a CLI option.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-11 -o json
- The command failed with a parsing error in the search query
- Error indicates the parser found '-' but expected 'and', 'or', or end of input

## Concepts
- CLI syntax error
- email search query
- himalaya CLI

_Importance: 3 · Confidence: 1_
