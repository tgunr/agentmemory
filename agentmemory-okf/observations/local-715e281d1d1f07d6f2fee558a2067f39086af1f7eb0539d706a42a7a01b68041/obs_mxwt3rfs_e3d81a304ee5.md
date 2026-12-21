---
type: CommandRun
title: Himalaya envelope list rejected --folder flag
description: Terminal command attempted to list Gmail INBOX envelopes using unsupported flag
resource: agentmemory://observation/obs_mxwt3rfs_e3d81a304ee5
tags: ["himalaya CLI", "email envelope listing", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-21T05:00:29.224508+00:00
source: agentmemory
session_id: local-715e281d1d1f07d6f2fee558a2067f39086af1f7eb0539d706a42a7a01b68041
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list envelope headers from the Gmail INBOX using himalaya, but the --folder flag is not supported by the envelope list subcommand. The command failed with an argument error, showing the correct usage only accepts --account. This matters because it reveals the CLI interface for fetching email envelopes does not support folder selection via this flag.

## Facts
- Command: cd ~ && /opt/homebrew/bin/himalaya envelope list --account gmail --folder INBOX --page-size 25 2&>1 | head -60
- Error: unexpected argument '--folder' found
- Correct usage: himalaya envelope list --account <NAME>
- Tool exit code was 0, command produced stderr error but no tool-level error
- Account targeted: gmail

## Concepts
- himalaya CLI
- email envelope listing
- command-line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
