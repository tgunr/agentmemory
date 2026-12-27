---
type: CommandRun
title: Himalaya envelope list fails with unexpected argument 'date'
description: Cron task querying email envelopes for default and gmail accounts
resource: agentmemory://observation/obs_my3cv2vs_b60a534d56b5
tags: ["himalaya CLI", "email envelope", "cron task", "command-line argument error", "commandrun"]
timestamp: 2026-12-25T19:00:13.528388+00:00
source: agentmemory
session_id: local-d866d8c6c1b946f21dc06d4e7c18355d871abdf7ab7536cb6b17a7f437703ec3
importance: 4
confidence: 1
---
# Summary

A cron-scheduled terminal command attempted to query email envelopes using the himalaya CLI across two accounts and two dates, but failed because 'date' was passed as a positional argument which the himalaya envelope list subcommand does not accept. The error appeared for all four account/date combinations, though the shell script itself exited with code 0.

## Facts
- Command attempted to list email envelopes via /opt/homebrew/bin/himalaya CLI for accounts 'default' and 'gmail' on dates 2026-12-24 and 2026-12-25
- All four invocations failed with "error: unexpected argument 'date' found" because 'date' was passed as a positional argument
- The 'himalaya envelope list' subcommand does not accept a positional 'date' argument
- Shell exit code was 0 despite himalaya errors; tool duration was 252ms with a 180s timeout
- Task ID: cron:4146a8cc1cca:590ac544fde24e6599d7d4d3aadcc13e

## Concepts
- himalaya CLI
- email envelope
- cron task
- command-line argument error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
