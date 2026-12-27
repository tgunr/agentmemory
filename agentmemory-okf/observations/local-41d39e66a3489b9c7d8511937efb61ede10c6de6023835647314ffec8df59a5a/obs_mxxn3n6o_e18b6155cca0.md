---
type: CommandRun
title: Ran himalaya envelope list with invalid date argument
description: Post-tool output from terminal command invoking himalaya CLI
resource: agentmemory://observation/obs_mxxn3n6o_e18b6155cca0
tags: ["himalaya", "email CLI", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-21T19:00:12.192346+00:00
source: agentmemory
session_id: local-41d39e66a3489b9c7d8511937efb61ede10c6de6023835647314ffec8df59a5a
importance: 4
confidence: 1
---
# Summary

The terminal hook recorded a command that first printed himalaya v2.1.0 version info and then tried to list envelopes for 2026-12-21 using a 'date' argument. The CLI rejected the command because 'envelope list' does not accept a positional date argument, though the shell command itself exited successfully.

## Facts
- himalaya version is v2.1.0 built for macos aarch64
- Enabled features include smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command attempted: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-21
- Error returned: unexpected argument 'date' found for 'envelope list'
- Command exit code was 0 with duration 887ms

## Concepts
- himalaya
- email CLI
- command-line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
