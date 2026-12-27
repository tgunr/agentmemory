---
type: CommandRun
title: himalaya envelope list fails with --folder flag
description: Cron task attempting to list INBOX for default and gmail accounts
resource: agentmemory://observation/obs_my46vehm_67e353c01f21
tags: ["himalaya CLI", "email CLI", "cron job", "command-line argument error", "commandrun"]
timestamp: 2026-12-26T09:00:17.050816+00:00
source: agentmemory
session_id: local-a045fdcc4cfb3a966609d0bdfcfd26eee003f921608076548abe57958c44118e
importance: 4
confidence: 1
---
# Summary

A cron job attempted to list email envelopes from the INBOX folder for two accounts using himalaya's envelope list command, but the --folder flag is not supported by that subcommand. Both account invocations failed with exit code 2, indicating the command syntax needs to be corrected to remove --folder.

## Facts
- Command used himalaya binary at /opt/homebrew/bin/himalaya
- Iterated over accounts: default and gmail
- Passed --folder INBOX --page-size 8 to envelope list subcommand
- Error: unexpected argument '--folder' found for both accounts
- Correct usage: himalaya envelope list --account <NAME>
- Exit code: 2, duration: 118ms
- Task ID: cron:4146a8cc1cca:263c4fae6f394291a66133ce64149a58

## Concepts
- himalaya CLI
- email CLI
- cron job
- command-line argument error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
