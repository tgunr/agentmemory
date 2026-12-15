---
type: file_write
title: Configure Himalaya email client
description: Writing config.toml for multiple email accounts
resource: agentmemory://observation/obs_mxnn04wi_5bca4a4ea4f0
tags: ["email configuration", "TOML", "IMAP/SMTP", "secure credential retrieval", "file_write"]
timestamp: 2026-12-14T18:59:46.770698+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 5
confidence: 1
---
# Summary

The user configured the Himalaya email client by writing a TOML configuration file. The configuration includes secure password retrieval mechanisms using environment variables from a hidden Hermes directory.

## Facts
- Configures two main accounts: default (iCloud/me.com) and gmail.
- Uses bash commands to securely fetch passwords from $HOME/.hermes/.env via grep.
- iCloud settings: imaps://imap.mail.me.com:993, smtp://smtp.mail.me.com:587.
- Gmail settings: imaps://imap.gmail.com:993, smtp://smtp.gmail.com:587.
- Includes mailbox alias mappings for Inbox, Sent, Drafts, and Trash for both providers.

## Concepts
- email configuration
- TOML
- IMAP/SMTP
- secure credential retrieval

## Files
- `/Users/davec/.config/himalaya/config.toml`
- `/Users/davec/.hermes/.env`

_Importance: 5 · Confidence: 1_
