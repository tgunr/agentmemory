---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list envelopes sorted by date
resource: agentmemory://observation/obs_mtx9ic55_f936bf76b436
tags: ["CLI argument parsing", "himalaya CLI", "envelope management", "commandrun"]
timestamp: 2026-09-11T18:00:53.749927+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_130021
importance: 3
confidence: 1
---
# Summary

An attempt to list envelopes using the Himalaya CLI failed because the '-s' argument was incorrectly parsed as '--page-size'. This indicates a syntax error or a change in the CLI argument parsing logic for the 'envelope list' command.

## Facts
- Command executed: himalaya envelope list --account default -s date -o json
- Error: invalid value 'date' for '--page-size <NUMBER>'
- The CLI misinterpreted the '-s' flag as '--page-size' instead of a sort flag

## Concepts
- CLI argument parsing
- himalaya CLI
- envelope management

_Importance: 3 · Confidence: 1_
