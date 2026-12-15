---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list emails via Himalaya CLI
resource: agentmemory://observation/obs_mtykp16r_35336c323f5c
tags: ["CLI syntax error", "email envelope management", "himalaya CLI", "commandrun"]
timestamp: 2026-09-12T16:01:48.094205+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_110040
importance: 2
confidence: 1
---
# Summary

An attempt to list the last 5 email envelopes for a specific date using the Himalaya CLI failed due to an incorrectly formatted query string. The CLI parser failed to recognize the flags as part of the search criteria or valid command arguments.

## Facts
- Command: himalaya envelope list --account default date 2026-09-12 -s 5 --account default
- Error: Syntax error in search email query
- Parser expected 'and', 'or', or end of input instead of '-s'

## Concepts
- CLI syntax error
- email envelope management
- himalaya CLI

_Importance: 2 · Confidence: 1_
