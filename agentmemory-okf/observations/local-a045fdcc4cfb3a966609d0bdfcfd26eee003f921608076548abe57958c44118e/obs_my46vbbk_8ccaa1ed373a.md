---
type: FileRead
title: Himalaya email client config read
description: cat ~/.config/himalaya/config.toml with passwords redacted
resource: agentmemory://observation/obs_my46vbbk_8ccaa1ed373a
tags: ["email client configuration", "IMAP/SMTP", "himalaya", "app password", "fileread"]
timestamp: 2026-12-26T09:00:12.944144+00:00
source: agentmemory
session_id: local-a045fdcc4cfb3a966609d0bdfcfd26eee003f921608076548abe57958c44118e
importance: 3
confidence: 1
---
# Summary

Read the himalaya email client configuration file. It defines two configured accounts (iCloud as default and Gmail via app password) plus one disabled account, with IMAP/SMTP server details and mailbox aliases. Passwords were redacted by the sed command before display, so no credentials were exposed.

## Facts
- Config file: ~/.config/himalaya/config.toml
- Default account: davec@mac.com (iCloud), IMAP imaps://imap.mail.me.com:993, SMTP smtp://smtp.mail.me.com:587 with STARTTLS
- Gmail account: davec@carltontc.com, IMAP imaps://imap.gmail.com:993, SMTP smtp://smtp.gmail.com:587 with STARTTLS, auth via GMAIL_APP_PW env var
- Mailbox aliases defined per account: inbox, sent, drafts, trash
- davec@polymicro.net account disabled because its App Password was rejected by Google
- All password values shown as <redacted>

## Concepts
- email client configuration
- IMAP/SMTP
- himalaya
- app password

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
