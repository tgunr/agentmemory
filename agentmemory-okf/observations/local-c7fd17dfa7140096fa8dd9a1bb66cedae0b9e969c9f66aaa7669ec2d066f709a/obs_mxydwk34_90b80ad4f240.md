---
type: CommandRun
title: himalaya envelope list fails with --folder argument
description: Terminal command attempted to list INBOX envelopes for default and gmail accounts
resource: agentmemory://observation/obs_mxydwk34_90b80ad4f240
tags: ["himalaya CLI", "command-line argument error", "commandrun"]
timestamp: 2026-12-22T07:30:31.216941+00:00
source: agentmemory
session_id: local-c7fd17dfa7140096fa8dd9a1bb66cedae0b9e969c9f66aaa7669ec2d066f709a
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes since 2026-12-19 for two himalaya accounts (default and gmail) using the --folder INBOX flag, but himalaya's envelope list subcommand does not accept --folder. Both accounts returned the same argument error, yet the overall command exited with code 0.

## Facts
- Command ran at 2026-12-22T07:30:31.216941+00:00, duration 14637ms
- Targeted himalaya accounts: default and gmail
- Command: /opt/homebrew/bin/himalaya envelope list --account $acct --folder INBOX --page-size 40 after 2026-12-19
- Error for both accounts: unexpected argument '--folder' found
- himalaya envelope list usage: himalaya envelope list --account <NAME>
- Command exit_code was 0 despite errors; is_error: false

## Concepts
- himalaya CLI
- command-line argument error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
