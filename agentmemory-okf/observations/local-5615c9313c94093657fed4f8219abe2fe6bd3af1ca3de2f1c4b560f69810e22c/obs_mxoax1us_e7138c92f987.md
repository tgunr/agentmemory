---
type: FileRead
title: Read Himalaya configuration
description: Inspecting email account configurations in config.toml
resource: agentmemory://observation/obs_mxoax1us_e7138c92f987
tags: ["TOML configuration", "IMAP/SMTP", "credential management", "bash command substitution", "fileread"]
timestamp: 2026-12-15T06:09:13.636642+00:00
source: agentmemory
session_id: local-5615c9313c94093657fed4f8219abe2fe6bd3af1ca3de2f1c4b560f69810e22c
importance: 3
confidence: 1
---
# Summary

The user read the Himalaya mail client configuration file to understand the account setups. The file reveals a pattern of using external environment variables stored in a hidden Hermes directory to manage credentials securely.

## Facts
- Config file is located at /Users/davec/.config/himalaya/config.toml
- Two accounts are configured: a default iCloud/me.com account and a Gmail account
- Passwords are not stored in plain text; they are retrieved via bash commands from $HOME/.hermes/.env
- iCloud account uses imaps://imap.mail.me.com:993 and smtp://smtp.mail.me.com:587
- Gmail account uses imaps://imap.gmail.com:993 and smtp://smtp.gmail.com:587

## Concepts
- TOML configuration
- IMAP/SMTP
- credential management
- bash command substitution

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
