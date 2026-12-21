---
type: FileRead
title: Read Himalaya email client config
description: /Users/davec/.config/himalaya/config.toml
resource: agentmemory://observation/obs_mxw7nsf5_658ee7dbaa47
tags: ["email client configuration", "Himalaya config.toml", "IMAP/SMTP account setup", "environment variable password retrieval", "fileread"]
timestamp: 2026-12-20T19:00:12.065258+00:00
source: agentmemory
session_id: local-c08163e790d04717a9dc52d1b7d47cb2020eb8805f805348fe7c4ba60f3e3e97
importance: 4
confidence: 1
---
# Summary

Read the Himalaya TOML config defining two email accounts (iCloud default and Gmail) with IMAP/SMTP settings and mailbox aliases. Passwords are not stored in plaintext; shell commands extract them from $HOME/.hermes/.env at runtime. A disabled Gmail account for polymicro.net is noted as rejected by Google.

## Facts
- Config is 41 lines, 1601 bytes, not truncated
- Default account: davec@mac.com via IMAP imaps://imap.mail.me.com:993 and SMTP smtp://smtp.mail.me.com:587
- Secondary account: davec@carltontc.com (Gmail) via IMAP imaps://imap.gmail.com:993 and SMTP smtp://smtp.gmail.com:587
- Both accounts retrieve passwords at runtime from $HOME/.hermes/.env using shell grep commands
- Third account davec@polymicro.net is commented out because its App Password was rejected by Google

## Concepts
- email client configuration
- Himalaya config.toml
- IMAP/SMTP account setup
- environment variable password retrieval

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 4 · Confidence: 1_
