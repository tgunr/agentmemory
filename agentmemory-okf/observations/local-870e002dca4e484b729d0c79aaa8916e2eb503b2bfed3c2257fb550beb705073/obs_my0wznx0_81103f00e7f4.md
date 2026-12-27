---
type: CommandRun
title: Inspect himalaya CLI help output
description: Verified himalaya email CLI is installed and enumerated its commands
resource: agentmemory://observation/obs_my0wznx0_81103f00e7f4
tags: ["email CLI", "himalaya", "IMAP/JMAP/Gmail/SMTP", "commandrun"]
timestamp: 2026-12-24T02:00:21.204551+00:00
source: agentmemory
session_id: local-870e002dca4e484b729d0c79aaa8916e2eb503b2bfed3c2257fb550beb705073
importance: 2
confidence: 1
---
# Summary

Checked that the himalaya email CLI is installed and working. Its help listing shows broad mailbox/message/attachment management plus backend-specific commands and account configuration options.

## Facts
- Command `/opt/homebrew/bin/himalaya --help` exited 0 with no error
- himalaya is a CLI to manage emails, supporting IMAP, JMAP, Gmail, Microsoft Graph, Maildir, M2dir, and SMTP backends
- Top-level commands include mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, help
- Config override via `-c/--config` (env HIMALAYA_CONFIG); account selection via `-a/--account`

## Concepts
- email CLI
- himalaya
- IMAP/JMAP/Gmail/SMTP

_Importance: 2 · Confidence: 1_
