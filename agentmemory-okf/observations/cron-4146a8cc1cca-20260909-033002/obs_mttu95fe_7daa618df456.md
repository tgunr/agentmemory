---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list envelopes for a specific date in JSON format
resource: agentmemory://observation/obs_mttu95fe_7daa618df456
tags: ["CLI syntax error", "himalaya cli", "query parsing", "commandrun"]
timestamp: 2026-09-09T08:30:32.370844+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_033002
importance: 3
confidence: 1
---
# Summary

An attempt to retrieve envelopes for 2026-09-09 via the Himalaya CLI failed because the command syntax incorrectly mixed search query parameters with CLI output flags. The parser interpreted '-o json' as part of the email search query rather than a tool option.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-09 -o json
- Error: query parser failed at '-o json'
- Parser expected 'and', 'or', or end of input instead of the output flag

## Concepts
- CLI syntax error
- himalaya cli
- query parsing

_Importance: 3 · Confidence: 1_
