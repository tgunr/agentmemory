---
type: CommandRun
title: Himalaya email CLI help output
description: Ran himalaya --help to inspect available commands and options
resource: agentmemory://observation/obs_mxwqyz42_8f5c1353bb03
tags: ["email CLI", "himalaya", "IMAP/JMAP/Gmail/Microsoft Graph/Maildir/SMTP backends", "commandrun"]
timestamp: 2026-12-21T04:00:46.658886+00:00
source: agentmemory
session_id: local-9ced39f7d86bdb1f7acf1468568a02e957b521066c7a1f467e8adb45320b0e0f
importance: 3
confidence: 1
---
# Summary

The agent ran the himalaya email CLI help command to discover its capabilities. The output confirms himalaya supports multiple email backends (IMAP, JMAP, Gmail, Microsoft Graph, Maildir, M2dir, PIMdir, SMTP) and provides shared commands for managing mailboxes, envelopes, flags, messages, and attachments, plus account configuration via TOML.

## Facts
- Command: /opt/homebrew/bin/himalaya --help 2>&1 | head -60
- Exit code: 0, status: ok
- Himalaya is a CLI to manage emails with commands for mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, and help
- Global options include -c/--config, -a/--account, -b/--backend (auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp), and --json

## Concepts
- email CLI
- himalaya
- IMAP/JMAP/Gmail/Microsoft Graph/Maildir/SMTP backends

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
