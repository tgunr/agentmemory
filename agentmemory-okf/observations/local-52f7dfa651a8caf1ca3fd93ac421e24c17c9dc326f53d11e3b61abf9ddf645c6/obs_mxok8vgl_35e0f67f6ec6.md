---
type: discovery
title: Investigate Himalaya CLI configuration
description: Checking installed version and account settings
resource: agentmemory://observation/obs_mxok8vgl_35e0f67f6ec6
tags: ["himalaya CLI", "IMAP/SMTP configuration", "shell command password injection", "TOML configuration", "discovery"]
timestamp: 2026-12-15T10:30:21.765151+00:00
source: agentmemory
session_id: local-52f7dfa651a8caf1ca3fd93ac421e24c17c9dc326f53d11e3b61abf9ddf645c6
importance: 5
confidence: 1
---
# Summary

The user inspected the Himalaya CLI environment to understand the current mail account configurations. The investigation revealed how credentials are dynamically loaded from an environment file using shell commands within the TOML configuration.

## Facts
- Himalaya v2.1.0 is installed via Homebrew at /opt/homebrew/bin/himalaya
- Configuration file is located at ~/.config/himalaya/config.toml
- Two accounts are configured: 'default' (iCloud/me.com) and 'gmail'
- Passwords for both accounts are retrieved via bash commands from $HOME/.hermes/.env
- The 'default' account uses imaps://imap.mail.me.com:993 and smtp://smtp.mail.me.com:587
- The 'gmail' account uses imaps://imap.gmail.com:993 and smtp://smtp.gmail.com:587

## Concepts
- himalaya CLI
- IMAP/SMTP configuration
- shell command password injection
- TOML configuration

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
