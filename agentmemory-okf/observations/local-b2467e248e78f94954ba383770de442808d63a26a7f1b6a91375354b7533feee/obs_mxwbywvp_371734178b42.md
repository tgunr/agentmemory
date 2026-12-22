---
type: CommandRun
title: himalaya envelope list fails with --folder argument
description: Terminal command attempted to list email envelopes for default and gmail accounts
resource: agentmemory://observation/obs_mxwbywvp_371734178b42
tags: ["himalaya CLI", "email envelope listing", "command-line argument validation", "commandrun"]
timestamp: 2026-12-20T21:00:49.525735+00:00
source: agentmemory
session_id: local-b2467e248e78f94954ba383770de442808d63a26a7f1b6a91375354b7533feee
importance: 4
confidence: 1
---
# Summary

A terminal command tried to list email envelopes from the default Junk folder and Gmail Spam folder using himalaya, but the CLI rejected the --folder flag because envelope list only accepts --account. The command completed with exit code 0 but produced usage errors for both accounts, indicating the wrong subcommand or flags were used for folder-scoped listing.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --folder Junk --page-size 8 and /opt/homebrew/bin/himalaya envelope list --account gmail --folder "[Gmail]/Spam" --page-size 8
- Error: unexpected argument '--folder' found; usage is himalaya envelope list --account <NAME>
- Exit code: 0, status: ok, duration: 210 ms, no error_message
- Task ID: cron:4146a8cc1cca:69fa1393cb5c4d878e04e2ec2c3fddf9

## Concepts
- himalaya CLI
- email envelope listing
- command-line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
