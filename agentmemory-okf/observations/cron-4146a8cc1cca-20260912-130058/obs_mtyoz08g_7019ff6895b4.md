---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list envelopes sorted by date
resource: agentmemory://observation/obs_mtyoz08g_7019ff6895b4
tags: ["CLI argument parsing error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-12T18:01:31.883057+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_130058
importance: 2
confidence: 1
---
# Summary

An attempt was made to list the 30 most recent envelopes using the himalaya CLI. The command failed because the parser misidentified the sort flag argument 'date' as the value for '--page-size'.

## Facts
- Command executed: himalaya envelope list --account default -s date -o desc
- Error: invalid value 'date' for '--page-size <NUMBER>'
- The tool interpreted the '-s' flag argument incorrectly, possibly due to argument parsing logic in the himalaya CLI

## Concepts
- CLI argument parsing error
- himalaya CLI

_Importance: 2 · Confidence: 1_
