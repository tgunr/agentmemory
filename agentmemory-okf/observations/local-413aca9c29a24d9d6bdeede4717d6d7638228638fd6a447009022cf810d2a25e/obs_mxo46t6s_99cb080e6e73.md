---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempting to list envelopes after a specific date
resource: agentmemory://observation/obs_mxo46t6s_99cb080e6e73
tags: ["CLI argument error", "himalaya CLI", "envelope listing", "commandrun"]
timestamp: 2026-12-15T03:00:51.652284+00:00
source: agentmemory
session_id: local-413aca9c29a24d9d6bdeede4717d6d7638228638fd6a447009022cf810d2a25e
importance: 3
confidence: 1
---
# Summary

The user attempted to list 'himalaya' envelopes filtered by a date string, but the command failed because the 'after' argument is not recognized by the himalaya CLI. The error output suggests checking '--help' for correct syntax.

## Facts
- Command used: himalaya envelope list --account default --json -s 25 "after 2026-12-14"
- Error: unexpected argument 'after 2026-12-14' found
- The CLI tool expects different syntax for date filtering

## Concepts
- CLI argument error
- himalaya CLI
- envelope listing

## Files
- `/tmp/herr.txt`

_Importance: 3 · Confidence: 1_
