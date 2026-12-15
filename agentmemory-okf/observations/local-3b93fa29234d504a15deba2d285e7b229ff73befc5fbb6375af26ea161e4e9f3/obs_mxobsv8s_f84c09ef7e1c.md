---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempted to list email envelopes for a specific date
resource: agentmemory://observation/obs_mxobsv8s_f84c09ef7e1c
tags: ["CLI argument parsing", "himalaya CLI", "email envelope listing", "commandrun"]
timestamp: 2026-12-15T06:33:58.060104+00:00
source: agentmemory
session_id: local-3b93fa29234d504a15deba2d285e7b229ff73befc5fbb6375af26ea161e4e9f3
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI with a date string as a positional argument. The command failed because 'date 2026-12-14' is not a valid argument for the 'envelope list' subcommand.

## Facts
- Command used: himalaya envelope list --account default --mailbox INBOX --page-size 50 "date 2026-12-14"
- Error: unexpected argument 'date 2026-12-14' found
- Exit code from command pipe: 2

## Concepts
- CLI argument parsing
- himalaya CLI
- email envelope listing

_Importance: 3 · Confidence: 1_
