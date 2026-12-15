---
type: FileRead
title: Read Himalaya configuration
description: Inspecting email account settings in config.toml
resource: agentmemory://observation/obs_mxo7p2m7_437c77bf8ee3
tags: ["TOML configuration", "IMAP/SMTP", "credential management", "shell command substitution", "fileread"]
timestamp: 2026-12-15T04:39:02.527346+00:00
source: agentmemory
session_id: local-bdd11de7cfbbba71aae209a4c6343598f2a5b662917e6de18542865dfff8a9b1
importance: 3
confidence: 1
---
# Summary

The user read the Himalaya CLI configuration file to understand how email accounts and authentication are managed. The configuration uses shell commands to dynamically fetch secrets from a .env file.

## Facts
- Configured accounts: [accounts.default] (iCloud) and [accounts.gmail] (Gmail).
- Passwords are retrieved via bash commands querying $HOME/.hermes/.env.
- iCloud settings use imaps://imap.mail.me.com:993 and smtp://smtp.mail.me.com:587.
- Gmail settings use imaps://imap.gmail.com:993 and smtp://smtp.gmail.com:587.

## Concepts
- TOML configuration
- IMAP/SMTP
- credential management
- shell command substitution

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
