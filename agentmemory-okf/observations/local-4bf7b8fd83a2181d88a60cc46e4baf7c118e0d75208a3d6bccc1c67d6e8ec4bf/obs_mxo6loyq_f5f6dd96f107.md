---
type: FileRead
title: Read Himalaya configuration
description: /Users/davec/.config/himalaya/config.toml
resource: agentmemory://observation/obs_mxo6loyq_f5f6dd96f107
tags: ["TOML configuration", "IMAP/SMTP", "credential management", "bash command substitution", "himalaya config", "fileread"]
timestamp: 2026-12-15T04:08:25.250261+00:00
source: agentmemory
session_id: local-4bf7b8fd83a2181d88a60cc46e4baf7c118e0d75208a3d6bccc1c67d6e8ec4bf
importance: 3
confidence: 1
---
# Summary

The user read the Himalaya configuration file to understand how email accounts and credentials are managed. The configuration uses shell commands to extract secrets from a hidden environment file.

## Facts
- Configures multiple email accounts for the Himalaya mail client.
- Default account (accounts.default) uses iCloud (imaps://imap.mail.me.com).
- Gmail account (accounts.gmail) uses imaps://imap.gmail.com.
- Passwords are retrieved dynamically via bash commands from $HOME/.hermes/.env using grep and cut.
- Uses EMAIL_PASSWORD and GMAIL_APP_PW environment variables.

## Concepts
- TOML configuration
- IMAP/SMTP
- credential management
- bash command substitution
- himalaya config

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
