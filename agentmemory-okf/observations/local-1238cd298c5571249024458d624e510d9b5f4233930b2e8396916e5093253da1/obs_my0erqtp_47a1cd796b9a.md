---
type: CommandRun
title: himalaya envelope list fails with unexpected date argument
description: Terminal command using himalaya CLI to list Gmail envelopes
resource: agentmemory://observation/obs_my0erqtp_47a1cd796b9a
tags: ["himalaya CLI", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-23T17:30:18.637167+00:00
source: agentmemory
session_id: local-1238cd298c5571249024458d624e510d9b5f4233930b2e8396916e5093253da1
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list Gmail envelopes using the himalaya CLI with a date filter passed as a positional argument. The himalaya envelope list subcommand rejected the argument and printed a usage error. This shows the date filtering syntax is incorrect and must be revised to use supported options instead of positional arguments.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail "after 2026-12-21" --page-size 100
- Error returned: unexpected argument 'after 2026-12-21' found
- himalaya envelope list does not accept positional date filter arguments
- Task ID: cron:4146a8cc1cca:4defa88cd85e478b8b7a5d0f63851d11

## Concepts
- himalaya CLI
- command-line argument parsing

_Importance: 4 · Confidence: 1_
