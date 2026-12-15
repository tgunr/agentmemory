---
type: CommandRun
title: Failed Himalaya envelope listing
description: Attempted to list envelopes sorted by date
resource: agentmemory://observation/obs_mtwca4ab_12922e8953f1
tags: ["CLI argument parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-11T02:30:42.989127+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_213014
importance: 3
confidence: 1
---
# Summary

An attempt to list envelopes using the Himalaya CLI failed because the flag '-s' was incorrectly interpreted as '--page-size' instead of the intended sort parameter. This suggests either a syntax error in the command or a change in the CLI's flag definitions.

## Facts
- Command used: himalaya envelope list --account default -s date -d desc
- Error: invalid value 'date' for '--page-size <NUMBER>'
- The CLI parser misinterpreted the '-s' flag as '--page-size'

## Concepts
- CLI argument parsing
- himalaya CLI

_Importance: 3 · Confidence: 1_
