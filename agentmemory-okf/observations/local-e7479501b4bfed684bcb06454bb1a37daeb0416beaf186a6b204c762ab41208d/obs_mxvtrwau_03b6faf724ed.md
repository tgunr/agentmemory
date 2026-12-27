---
type: CommandRun
title: himalaya message read failed due to unsupported --no-headers flag
description: Attempted to read 5 emails across gmail and default accounts; all commands errored
resource: agentmemory://observation/obs_mxvtrwau_03b6faf724ed
tags: ["himalaya CLI", "email message read", "command-line flag error", "commandrun"]
timestamp: 2026-12-20T12:31:29.093207+00:00
source: agentmemory
session_id: local-e7479501b4bfed684bcb06454bb1a37daeb0416beaf186a6b204c762ab41208d
importance: 3
confidence: 1
---
# Summary

A shell loop attempted to read email messages via the himalaya CLI for several message IDs across two accounts. Every invocation failed because --no-headers is not a recognized argument for `himalaya message read`. The command was likely intended to inspect email content (including a sanoid critical alert) without headers, but the flag must be removed or replaced with a supported option.

## Facts
- Command used /opt/homebrew/bin/himalaya message read with --account and --no-headers flags
- All 5 message reads failed with "error: unexpected argument '--no-headers' found"
- Gmail message IDs attempted: 114719, 114775, 114766, 114767
- Default account message ID attempted: 369766 (noted as sanoid critical)
- Exit code was 0 despite all commands producing errors
- Error tip suggests using '-- --no-headers' to pass the value, but the flag itself is not valid for this subcommand

## Concepts
- himalaya CLI
- email message read
- command-line flag error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
