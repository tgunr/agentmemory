---
type: CommandRun
title: Himalaya CLI email search error
description: Attempting to list envelopes after a specific date
resource: agentmemory://observation/obs_mtomqagh_fbbd1d016508
tags: ["CLI query syntax", "email envelope filtering", "himalaya cli", "commandrun"]
timestamp: 2026-09-05T17:01:04.236965+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_120039
importance: 2
confidence: 1
---
# Summary

The user attempted to filter email envelopes by date using the Himalaya CLI. The search query syntax provided is invalid according to the CLI's parser, preventing the retrieval of recent envelopes.

## Facts
- Command used: himalaya envelope list --account default date after 2026-09-05
- Error: failed to parse search query `date after 2026-09-05`
- Parser error indicates 'after' is not a recognized keyword at position 11

## Concepts
- CLI query syntax
- email envelope filtering
- himalaya cli

_Importance: 2 · Confidence: 1_
