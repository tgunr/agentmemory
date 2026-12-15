---
type: file_write
title: Configure Himalaya email client
description: Creating config.toml for IMAP/SMTP accounts
resource: agentmemory://observation/obs_mxnmqr2w_bcdb436f4971
tags: ["TOML configuration", "IMAP/SMTP configuration", "secure credential retrieval", "himalaya client", "file_write"]
timestamp: 2026-12-14T18:52:28.952125+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 5
confidence: 1
---
# Summary

The Himalaya email client configuration was written to config.toml. It sets up the primary iCloud account and implements a secure pattern for password retrieval via environment file parsing.

## Facts
- Configures a default iCloud account (davec@mac.com)
- Uses bash commands to securely fetch passwords from $HOME/.hermes/.env
- IMAP server: imaps://imap.mail.me.com:993
- SMTP server: smtp://smtp.mail.me.com:587 with STARTTLS
- Gmail configuration is documented but disabled due to rejected App Password

## Concepts
- TOML configuration
- IMAP/SMTP configuration
- secure credential retrieval
- himalaya client

## Files
- `/Users/davec/.config/himalaya/config.toml`
- `/Users/davec/.hermes/.env`

_Importance: 5 · Confidence: 1_
