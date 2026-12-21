---
type: CommandRun
title: himalaya CLI version check and envelope list command failed
description: Ran /opt/homebrew/bin/himalaya on macOS; envelope list rejected 'date' argument
resource: agentmemory://observation/obs_mxwllbio_284d1e37ec3c
tags: ["himalaya email client CLI", "envelope list command syntax", "macOS homebrew", "commandrun"]
timestamp: 2026-12-21T01:30:11.472117+00:00
source: agentmemory
session_id: local-03c774395329fad06c0d1f394c193ffaa98399e24964101111875c54597a8705
importance: 5
confidence: 1
---
# Summary

The terminal tool checked the himalaya version and attempted to list email envelopes for a specific date. Himalaya v2.1.0 is installed on macOS with broad protocol support, but its `envelope list` subcommand does not accept a positional date argument, causing a usage error. This matters because it shows the correct CLI syntax for filtering by date is still unknown.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- `himalaya envelope list --account default date 2026-12-20` failed with "error: unexpected argument 'date' found"
- Command exit code was 0 despite the CLI error output; tool status ok, duration 633ms
- Ran under task_id cron:4146a8cc1cca:4b966ff24dd14d2babf3cdf27d7ff003

## Concepts
- himalaya email client CLI
- envelope list command syntax
- macOS homebrew

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
