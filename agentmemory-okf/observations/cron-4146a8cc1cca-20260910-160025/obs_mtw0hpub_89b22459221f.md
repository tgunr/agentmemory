---
type: CommandRun
title: Himalaya envelope list command failed
description: Attempting to list envelopes for a specific date
resource: agentmemory://observation/obs_mtw0hpub_89b22459221f
tags: ["CLI syntax error", "himalaya CLI", "envelope management", "commandrun"]
timestamp: 2026-09-10T21:00:42.128166+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_160025
importance: 3
confidence: 0.9
---
# Summary

The attempt to list envelopes via the himalaya CLI failed due to a syntax error. The CLI misinterpreted the positional argument 'date' as the value for the '--page-size' flag, suggesting an incorrect command structure or flag ordering.

## Facts
- Command: himalaya envelope list --account default -s date -o json date 2026-09-10 2&>1 | head -c 6000
- Error: invalid value 'date' for '--page-size <NUMBER>': invalid digit found in string

## Concepts
- CLI syntax error
- himalaya CLI
- envelope management

_Importance: 3 · Confidence: 0.9_
