---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list envelopes sorted by date
resource: agentmemory://observation/obs_mtw5v8fd_18bdcb2205f0
tags: ["CLI argument parsing", "himalaya CLI", "command line error", "commandrun"]
timestamp: 2026-09-10T23:31:10.820490+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_183047
importance: 3
confidence: 1
---
# Summary

The user attempted to list envelopes using the himalaya CLI sorted by date, but the command failed because the parser incorrectly mapped the '-s' flag to '--page-size' instead of a sort parameter. This indicates a syntax error or a CLI version mismatch in argument handling.

## Facts
- Command: himalaya envelope list --account default -s date -o json
- Error: invalid value 'date' for '--page-size <NUMBER>'
- The CLI misinterpreted the '-s' flag as '--page-size'

## Concepts
- CLI argument parsing
- himalaya CLI
- command line error

_Importance: 3 · Confidence: 1_
