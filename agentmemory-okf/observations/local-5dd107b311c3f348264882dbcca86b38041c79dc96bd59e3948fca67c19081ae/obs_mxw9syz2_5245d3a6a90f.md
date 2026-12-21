---
type: CommandRun
title: Himalaya email client version and envelope search help
description: Terminal command execution showing v2.1.0 features and search DSL
resource: agentmemory://observation/obs_mxw9syz2_5245d3a6a90f
tags: ["himalaya", "email client", "IMAP", "JMAP", "envelope search", "query DSL", "command line help", "commandrun"]
timestamp: 2026-12-20T20:00:13.070979+00:00
source: agentmemory
session_id: local-5dd107b311c3f348264882dbcca86b38041c79dc96bd59e3948fca67c19081ae
importance: 5
confidence: 1
---
# Summary

The terminal command executed successfully, displaying himalaya v2.1.0 version information with multiple backend features enabled on macOS aarch64, followed by help output for the envelope search subcommand. The search command supports a cross-backend query DSL for filtering email envelopes by date, sender, recipient, subject, body, and flags, with boolean logic and sorting capabilities.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, git revision unknown
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- envelope search supports query DSL with date/after/from/to/subject/body/flag conditions
- Query DSL supports and/or/not operators, parentheses grouping, and order by sorting
- CLI options: --mailbox, --page, --page-size, --max-width, --recipient, --has-attachment, --config, --account
- Default page size fallback is 25 when config not set
- Command exited with code 0 after 719ms, no errors

## Concepts
- himalaya
- email client
- IMAP
- JMAP
- envelope search
- query DSL
- command line help

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
