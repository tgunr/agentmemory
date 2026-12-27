---
type: CommandRun
title: Himalaya envelope list fails with invalid 'date' argument
description: Terminal command execution via post_tool_call hook
resource: agentmemory://observation/obs_mxz7wcqu_a23cb87edfaf
tags: ["CLI command error", "himalaya email client", "invalid argument", "commandrun"]
timestamp: 2026-12-22T21:30:10.182842+00:00
source: agentmemory
session_id: local-7f9f6755630e6b07856ca7ce1acb6beb5fc4cba56ea5e9969e66962b833498e9
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to verify himalaya installation and list email envelopes for two accounts on a specific date. The version output succeeded, but the `himalaya envelope list` subcommand rejected the positional `date` argument for both the default and gmail accounts, causing the command to exit with code 2. This indicates the date filter syntax is incorrect or unsupported in this CLI invocation.

## Facts
- Command: /opt/homebrew/bin/himalaya --version; envelope list for accounts default and gmail on date 2026-12-22
- Himalaya v2.1.0 built for macOS aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Version check succeeded; both envelope list subcommands failed with: error: unexpected argument 'date' found
- Exit code: 2, duration: 635ms, status: error
- Task ID: cron:4146a8cc1cca:5aa886fcdd4149b2967e106fc605ec37

## Concepts
- CLI command error
- himalaya email client
- invalid argument

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
