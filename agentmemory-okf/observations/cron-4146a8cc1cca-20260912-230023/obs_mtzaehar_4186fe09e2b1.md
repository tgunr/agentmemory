---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list envelopes sorted by date and description
resource: agentmemory://observation/obs_mtzaehar_4186fe09e2b1
tags: ["CLI argument parsing", "Himalaya CLI", "commandrun"]
timestamp: 2026-09-13T04:01:25.776111+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_230023
importance: 3
confidence: 1
---
# Summary

An attempt to list envelopes via the Himalaya CLI failed because the parser misidentified the sort flag '-s' as the page-size parameter. This indicates a potential CLI argument parsing error or a syntax mismatch for the specific version of the tool being used.

## Facts
- Command used: himalaya envelope list --account default -s date,desc
- Error: invalid value 'date,desc' for '--page-size <NUMBER>'
- The CLI incorrectly parsed the '-s' flag as '--page-size' instead of a sort flag

## Concepts
- CLI argument parsing
- Himalaya CLI

_Importance: 3 · Confidence: 1_
