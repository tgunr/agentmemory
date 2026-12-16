---
type: CommandRun
title: Failed Himalaya Envelope List Command
description: Attempted to list envelopes sorted by date
resource: agentmemory://observation/obs_mtsz7hfm_b08b1270e5ef
tags: ["CLI argument parsing error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T18:01:26.527972+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_130052
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes sorted by date failed because the himalaya CLI misparsed the arguments. The error indicates that 'date' was incorrectly passed to a numeric page-size parameter.

## Facts
- Command executed: himalaya envelope list --account default -s date desc 2&>1 | tail -20
- Error: invalid value 'date' for '--page-size <NUMBER>'
- The CLI parser incorrectly interpreted the '-s' flag or its argument as '--page-size'

## Concepts
- CLI argument parsing error
- himalaya CLI

_Importance: 3 · Confidence: 1_
