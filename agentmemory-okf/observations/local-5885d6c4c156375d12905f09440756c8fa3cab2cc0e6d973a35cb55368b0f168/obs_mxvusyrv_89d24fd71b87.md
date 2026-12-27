---
type: CommandRun
title: himalaya envelope list fails with invalid date argument
description: Attempted to list email envelopes by date for default and gmail accounts
resource: agentmemory://observation/obs_mxvusyrv_89d24fd71b87
tags: ["himalaya CLI", "email envelope listing", "CLI argument parsing error", "commandrun"]
timestamp: 2026-12-20T13:00:18.569605+00:00
source: agentmemory
session_id: local-5885d6c4c156375d12905f09440756c8fa3cab2cc0e6d973a35cb55368b0f168
importance: 3
confidence: 1
---
# Summary

A shell loop attempted to list email envelopes using himalaya CLI for two accounts across two dates, passing dates as positional arguments. The himalaya envelope list subcommand does not accept a date positional argument, so every invocation failed with the same usage error. This reveals the correct CLI syntax needs to be determined before date-filtered envelope listing can work.

## Facts
- Command used /opt/homebrew/bin/himalaya envelope list with --account and --page-size flags plus a positional date argument
- Error: unexpected argument 'date' found for all four account/date combinations
- Accounts iterated: default, gmail
- Dates iterated: 2026-12-19, 2026-12-20
- Exit code was 0 despite errors being printed to stderr

## Concepts
- himalaya CLI
- email envelope listing
- CLI argument parsing error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
