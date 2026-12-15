---
type: CommandRun
title: Himalaya CLI command failure
description: Attempted to list envelopes with sorting
resource: agentmemory://observation/obs_mtt5m01y_6b9cb82e5315
tags: ["CLI argument parsing", "himalaya CLI", "command line error", "commandrun"]
timestamp: 2026-09-08T21:00:41.531979+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_160014
importance: 3
confidence: 1
---
# Summary

The user attempted to list Himalaya envelopes sorted by date using the CLI. The command failed because the tool incorrectly parsed the '-s' flag as the '--page-size' argument, indicating a potential syntax error or CLI argument ordering issue.

## Facts
- Command used: himalaya envelope list --account default -s date -o json
- Error message: invalid value 'date' for '--page-size <NUMBER>'
- The CLI misinterpreted the '-s' flag as '--page-size' instead of a sort flag

## Concepts
- CLI argument parsing
- himalaya CLI
- command line error

_Importance: 3 · Confidence: 1_
