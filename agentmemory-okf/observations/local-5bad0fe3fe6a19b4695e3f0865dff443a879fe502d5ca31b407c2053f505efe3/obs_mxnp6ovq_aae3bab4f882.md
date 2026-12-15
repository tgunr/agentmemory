---
type: FileRead
title: Read Himalaya configuration
description: /Users/davec/.config/himalaya/config.toml
resource: agentmemory://observation/obs_mxnp6ovq_aae3bab4f882
tags: ["TOML configuration", "IMAP/SMTP", "shell command password retrieval", "fileread"]
timestamp: 2026-12-14T20:00:51.830318+00:00
source: agentmemory
session_id: local-5bad0fe3fe6a19b4695e3f0865dff443a879fe502d5ca31b407c2053f505efe3
importance: 3
confidence: 1
---
# Summary

The user read the Himalaya email client configuration file to understand account setups and how credentials are managed. The configuration uses shell commands to extract passwords from a local .env file.

## Facts
- Contains configuration for two email accounts: default (iCloud/me.com) and gmail.
- Passwords are retrieved dynamically via bash commands from $HOME/.hermes/.env
- iCloud uses imaps://imap.mail.me.com:993 and smtp://smtp.mail.me.com:587
- Gmail uses imaps://imap.gmail.com:993 and smtp://smtp.gmail.com:587

## Concepts
- TOML configuration
- IMAP/SMTP
- shell command password retrieval

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
