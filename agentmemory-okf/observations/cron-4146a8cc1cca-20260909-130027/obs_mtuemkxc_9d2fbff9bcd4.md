---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list emails via CLI with date filter
resource: agentmemory://observation/obs_mtuemkxc_9d2fbff9bcd4
tags: ["CLI syntax error", "email query parsing", "himalaya cli", "commandrun"]
timestamp: 2026-09-09T18:00:51.309113+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_130027
importance: 2
confidence: 1
---
# Summary

The attempt to list email envelopes for a specific date via the Himalaya CLI failed because the query parser incorrectly handled the flag positioning. The tool expects boolean operators (and/or) in the query string and failed when encountering the output flag.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-09 -o json
- Error: CLI failed to parse query due to syntax error
- Error message indicates `-o` was interpreted as part of the search query rather than a CLI flag

## Concepts
- CLI syntax error
- email query parsing
- himalaya cli

_Importance: 2 · Confidence: 1_
