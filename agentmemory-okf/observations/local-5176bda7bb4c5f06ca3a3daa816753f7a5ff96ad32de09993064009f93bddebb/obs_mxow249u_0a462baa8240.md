---
type: FileRead
title: Read Himalaya configuration
description: Examining ~/.config/himalaya/config.toml
resource: agentmemory://observation/obs_mxow249u_0a462baa8240
tags: ["TOML configuration", "IMAP/SMTP", "credential management", "shell command substitution", "fileread"]
timestamp: 2026-12-15T16:01:01.986289+00:00
source: agentmemory
session_id: local-5176bda7bb4c5f06ca3a3daa816753f7a5ff96ad32de09993064009f93bddebb
importance: 3
confidence: 1
---
# Summary

The user inspected the Himalaya terminal mail client configuration. The file reveals how IMAP and SMTP credentials are dynamically loaded from a separate Hermes environment file using shell commands.

## Facts
- Himalaya config contains two accounts: 'default' (iCloud/me.com) and 'gmail'.
- Passwords are retrieved via bash commands from $HOME/.hermes/.env using grep/cut.
- Default account uses imaps://imap.mail.me.com:993 and smtp://smtp.mail.me.com:587.
- Gmail account uses imaps://imap.gmail.com:993 and smtp://smtp.gmail.com:587.

## Concepts
- TOML configuration
- IMAP/SMTP
- credential management
- shell command substitution

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/.env`

_Importance: 3 · Confidence: 1_
