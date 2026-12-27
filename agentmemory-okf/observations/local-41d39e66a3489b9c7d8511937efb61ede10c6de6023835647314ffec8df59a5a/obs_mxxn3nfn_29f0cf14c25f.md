---
type: CommandRun
title: Himalaya envelope list rejected date argument
description: Terminal command to list Gmail envelopes failed with invalid argument error
resource: agentmemory://observation/obs_mxxn3nfn_29f0cf14c25f
tags: ["CLI email client", "himalaya", "command-line argument validation", "commandrun"]
timestamp: 2026-12-21T19:00:12.515478+00:00
source: agentmemory
session_id: local-41d39e66a3489b9c7d8511937efb61ede10c6de6023835647314ffec8df59a5a
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes using himalaya for the Gmail account on 2026-12-21. The underlying himalaya command rejected the positional date argument, printing a usage error instead of envelope data. The terminal wrapper reported success (exit code 0) even though the email CLI command itself failed.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-21 2&>1 | head -60
- Error: unexpected argument 'date' found
- himalaya envelope list usage: himalaya envelope list [OPTIONS]
- Terminal wrapper exit code 0, status ok, duration 266ms
- Task ID: cron:4146a8cc1cca:e6b220a6c719404f9d40b47540541f9c

## Concepts
- CLI email client
- himalaya
- command-line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
