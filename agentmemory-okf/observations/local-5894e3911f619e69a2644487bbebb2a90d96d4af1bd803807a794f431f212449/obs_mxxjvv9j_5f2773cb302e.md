---
type: CommandRun
title: himalaya envelope list failed due to invalid 'date' argument
description: Terminal command run to list email envelopes for 2026-12-21 on default and gmail accounts
resource: agentmemory://observation/obs_mxxjvv9j_5f2773cb302e
tags: ["himalaya email CLI", "envelope list command syntax", "command-line argument validation", "commandrun"]
timestamp: 2026-12-21T17:30:10.567481+00:00
source: agentmemory
session_id: local-5894e3911f619e69a2644487bbebb2a90d96d4af1bd803807a794f431f212449
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to check the himalaya email client version and list envelopes for December 21, 2026 across two accounts. The client reports version 2.1.0 with broad protocol support including Gmail, JMAP, and IMAP. However, the envelope list subcommand rejected the positional 'date' argument for both accounts, indicating the syntax used was invalid for this version of himalaya.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macos aarch64
- Build features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command attempted: himalaya envelope list --account default date 2026-12-21 and --account gmail date 2026-12-21
- Both accounts returned: error: unexpected argument 'date' found
- himalaya envelope list does not accept a positional date argument; correct usage requires OPTIONS only
- Command duration 880ms, exit_code 0, tool status ok

## Concepts
- himalaya email CLI
- envelope list command syntax
- command-line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
