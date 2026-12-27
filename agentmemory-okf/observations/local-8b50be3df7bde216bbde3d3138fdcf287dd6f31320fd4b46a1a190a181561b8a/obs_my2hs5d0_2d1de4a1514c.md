---
type: CommandRun
title: Himalaya envelope list fails with unexpected 'date' argument
description: Terminal command checked CLI version and attempted envelope listing for default and gmail accounts
resource: agentmemory://observation/obs_my2hs5d0_2d1de4a1514c
tags: ["himalaya CLI", "envelope list subcommand", "command-line argument error", "commandrun"]
timestamp: 2026-12-25T04:30:08.676574+00:00
source: agentmemory
session_id: local-8b50be3df7bde216bbde3d3138fdcf287dd6f31320fd4b46a1a190a181561b8a
importance: 3
confidence: 1
---
# Summary

A terminal command verified the himalaya CLI version and tried to list email envelopes for default and gmail accounts filtered by date 2026-12-24. The version check succeeded, but both envelope list invocations rejected `date` as a positional argument, showing the CLI does not support that usage pattern.

## Facts
- himalaya v2.1.0 installed via Homebrew on macOS aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command attempted `/opt/homebrew/bin/himalaya envelope list --account default date 2026-12-24` and same for gmail account
- Both envelope list commands returned `error: unexpected argument 'date' found`
- Exit code was 0; duration 962ms; task ID cron:4146a8cc1cca:ccb44672c82947fd816f5c57a9927239

## Concepts
- himalaya CLI
- envelope list subcommand
- command-line argument error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
