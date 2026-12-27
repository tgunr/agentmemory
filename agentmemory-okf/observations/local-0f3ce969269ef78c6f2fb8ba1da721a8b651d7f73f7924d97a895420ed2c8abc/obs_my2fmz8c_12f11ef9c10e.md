---
type: CommandRun
title: himalaya envelope list rejected invalid date argument
description: Terminal command listing envelopes for default and gmail accounts on 2026-12-24
resource: agentmemory://observation/obs_my2fmz8c_12f11ef9c10e
tags: ["CLI email client", "himalaya", "command-line argument validation", "envelope list", "commandrun"]
timestamp: 2026-12-25T03:30:08.220472+00:00
source: agentmemory
session_id: local-0f3ce969269ef78c6f2fb8ba1da721a8b651d7f73f7924d97a895420ed2c8abc
importance: 4
confidence: 1
---
# Summary

A terminal command was run to verify himalaya CLI version and list email envelopes for the default and gmail accounts dated 2026-12-24. The version check succeeded, showing v2.1.0 with multiple backend and mailbox features, but the envelope list subcommand rejected the date argument for both accounts. This indicates the CLI invocation used incorrect syntax for date-based filtering and must be revised.

## Facts
- himalaya version v2.1.0 on macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command attempted: himalaya envelope list --account default date 2026-12-24 and himalaya envelope list --account gmail date 2026-12-24
- Both account invocations returned error: unexpected argument 'date' found, followed by usage help for himalaya envelope list
- The date positional argument is not supported by himalaya envelope list; command syntax must be corrected
- Exit code was 0 and is_error was false despite error text appearing in tool output

## Concepts
- CLI email client
- himalaya
- command-line argument validation
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
