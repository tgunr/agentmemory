---
type: CommandRun
title: himalaya CLI envelope list rejects date argument
description: Terminal command run to check himalaya version and list envelopes for 2026-12-23
resource: agentmemory://observation/obs_my1d26t5_bd295a2c42bd
tags: ["CLI command execution", "himalaya email client", "envelope list subcommand", "commandrun"]
timestamp: 2026-12-24T09:30:12.857771+00:00
source: agentmemory
session_id: local-6b77848c70b00a6854819f4b3a7b37379491b644701a62d5b5334a7b63fd19f8
importance: 5
confidence: 1
---
# Summary

A terminal command was run to check the himalaya CLI version and list email envelopes for account default on 2026-12-23. The version check succeeded showing v2.1.0 with multiple backend features, but the envelope list subcommand rejected the positional date argument, revealing that date filtering is not supported as a CLI argument for this subcommand. The overall shell exit code was 0 because the error occurred in the second command of a semicolon-separated sequence.

## Facts
- himalaya v2.1.0 installed via Homebrew on macOS aarch64 with features smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command `/opt/homebrew/bin/himalaya envelope list --account default date 2026-12-23` failed with error "unexpected argument 'date' found"
- `himalaya envelope list` accepts only OPTIONS and does not support a positional date argument
- Shell command exit code was 0 despite the himalaya subcommand error due to semicolon sequencing and pipe to head
- Task ID: cron:4146a8cc1cca:9dc22ad0b0634dc6895f4d538eb4c324

## Concepts
- CLI command execution
- himalaya email client
- envelope list subcommand

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
