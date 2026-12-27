---
type: FileRead
title: Read Himalaya mail configuration
description: Configured two email accounts: default iCloud and non-default Gmail
resource: agentmemory://observation/obs_my1lmqlv_66cdcfe6d843
tags: ["Himalaya mail client", "TOML configuration", "IMAP", "SMTP", "STARTTLS", "app password", "environment variables", "fileread"]
timestamp: 2026-12-24T13:30:08.563585+00:00
source: agentmemory
session_id: local-fab192e613ee4aae70104c0acd224cbd0b3139cb7ca8494d11afec7e74fb5394
importance: 3
confidence: 1
---
# Summary

The configuration defines Himalaya mail accounts for iCloud and Gmail, with per-account mailbox naming and IMAP/SMTP settings. It is useful for understanding how mail is authenticated and which account is default.

## Facts
- File is /Users/davec/.config/himalaya/config.toml, 41 lines, 1601 bytes, read successfully with no errors.
- Default account accounts.default uses davec@mac.com with display name Dave; mailbox aliases map inbox to INBOX, sent to Sent Messages, drafts to Drafts, and trash to Deleted Messages.
- Default account uses IMAP imaps://imap.mail.me.com:993 and SMTP smtp://smtp.mail.me.com:587 with STARTTLS, authenticating as davec@mac.com.
- Gmail account accounts.gmail uses davec@carltontc.com, display name Dave (Carlton), default = false, with Gmail mailbox aliases and imaps://imap.gmail.com:993 / smtp://smtp.gmail.com:587.
- Both accounts retrieve passwords by reading environment variables from $HOME/.hermes/.env: EMAIL_PASSWORD for the default account and GMAIL_APP_PW for Gmail, using bash grep/cut/tr commands in config.
- A davec@polymicro.net account is documented as disabled because its App Password was rejected by Google.

## Concepts
- Himalaya mail client
- TOML configuration
- IMAP
- SMTP
- STARTTLS
- app password
- environment variables

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
