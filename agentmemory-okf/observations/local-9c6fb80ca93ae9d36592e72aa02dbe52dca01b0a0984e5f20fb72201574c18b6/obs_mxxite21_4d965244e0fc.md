---
type: CommandRun
title: Himalaya envelope list fails with invalid 'date' argument
description: Terminal command listing Gmail envelopes for 2026-12-20 and 2026-12-21
resource: agentmemory://observation/obs_mxxite21_4d965244e0fc
tags: ["himalaya CLI", "command-line argument validation", "shell loop error handling", "commandrun"]
timestamp: 2026-12-21T17:00:15.337160+00:00
source: agentmemory
session_id: local-9c6fb80ca93ae9d36592e72aa02dbe52dca01b0a0984e5f20fb72201574c18b6
importance: 4
confidence: 1
---
# Summary

A shell loop tried to list Gmail envelopes via himalaya for two dates, but the CLI rejected 'date' as an unexpected argument for the 'envelope list' subcommand. The outer command exited with code 0 despite the CLI errors, so the failure may be masked from callers.

## Facts
- Command: for d in 2026-12-20 2026-12-21; do echo "=== gmail $d ==="; /opt/homebrew/bin/himalaya envelope list --account gmail date $d 2&>1 | grep -v '^$'; done
- Himalaya returned "error: unexpected argument 'date' found" for both dates
- Valid usage shown: himalaya envelope list [OPTIONS]
- Exit code 0, status ok, error_message null
- Duration 212ms, task ID cron:4146a8cc1cca:47ae7d6da02f4e04bbdc27afde41d2db

## Concepts
- himalaya CLI
- command-line argument validation
- shell loop error handling

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
