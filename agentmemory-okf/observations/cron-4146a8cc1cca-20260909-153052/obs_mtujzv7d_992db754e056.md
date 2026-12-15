---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempting to list envelopes by date via CLI
resource: agentmemory://observation/obs_mtujzv7d_992db754e056
tags: ["CLI argument parsing", "himalaya CLI", "envelope management", "commandrun"]
timestamp: 2026-09-09T20:31:09.232568+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_153052
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes sorted by date failed because the 'himalaya' CLI tool incorrectly parsed the '-s date' argument as a page size parameter. This indicates a syntax error or a change in the CLI argument structure that prevents sorting by date.

## Facts
- Command executed: himalaya envelope list --account default -s date -o json
- Error: invalid value 'date' for '--page-size <NUMBER>': invalid digit found in string
- The CLI is misinterpreting the '-s' (sort) flag as a '--page-size' flag or encountering a parsing conflict

## Concepts
- CLI argument parsing
- himalaya CLI
- envelope management

_Importance: 3 · Confidence: 1_
