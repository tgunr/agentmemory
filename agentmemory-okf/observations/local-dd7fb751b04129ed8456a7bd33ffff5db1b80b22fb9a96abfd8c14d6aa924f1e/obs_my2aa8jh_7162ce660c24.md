---
type: CommandRun
title: himalaya envelope search help retrieved
description: Executed himalaya envelope search --account default --help via terminal
resource: agentmemory://observation/obs_my2aa8jh_7162ce660c24
tags: ["himalaya email CLI", "envelope search query DSL", "terminal command execution", "commandrun"]
timestamp: 2026-12-25T01:00:15.677044+00:00
source: agentmemory
session_id: local-dd7fb751b04129ed8456a7bd33ffff5db1b80b22fb9a96abfd8c14d6aa924f1e
importance: 3
confidence: 1
---
# Summary

Retrieved help text for the himalaya email CLI's envelope search subcommand. The command succeeded with exit code 0 and displayed usage syntax, query conditions (date, from, to, subject, body, flag), and options for mailbox selection and pagination. This confirms the search interface for querying email envelopes across backends.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --help 2&>1 | head -30
- Exit code: 0, status: ok, duration: 216ms
- himalaya envelope search supports query DSL with date, after, from, to, subject, body, flag conditions
- Options include -m/--mailbox, -p/--page (default 1), -s/--page-size
- Task ID: cron:4146a8cc1cca:7c293c8a65fe4c389aaca2fcf63c5339

## Concepts
- himalaya email CLI
- envelope search query DSL
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
