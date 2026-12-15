---
type: FileRead
title: Read Himalaya configuration
description: /Users/davec/.config/himalaya/config.toml
resource: agentmemory://observation/obs_mxno43ax_69cf6ec3c704
tags: ["TOML configuration", "IMAP/SMTP configuration", "dynamic credential loading", "bash command substitution", "fileread"]
timestamp: 2026-12-14T19:30:50.937938+00:00
source: agentmemory
session_id: local-9817207d7e45ebdf8881aa7074c6119aa3f98c96af887c506c3363798048a5aa
importance: 3
confidence: 1
---
# Summary

The user read the Himalaya mail client configuration file to understand account setups and how credentials are being dynamically loaded from an environment file.

## Facts
- Configures two email accounts: 'default' (iCloud/me.com) and 'gmail' (davec@carltontc.com).
- Passwords for both accounts are retrieved via bash commands from $HOME/.hermes/.env using grep and cut.
- iCloud settings use imaps://imap.mail.me.com:993 and smtp://smtp.mail.me.com:587.
- Gmail settings use imaps://imap.gmail.com:993 and smtp://smtp.gmail.com:587.
- A third account (polymicro.net) is noted as disabled due to rejected App Password.

## Concepts
- TOML configuration
- IMAP/SMTP configuration
- dynamic credential loading
- bash command substitution

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
