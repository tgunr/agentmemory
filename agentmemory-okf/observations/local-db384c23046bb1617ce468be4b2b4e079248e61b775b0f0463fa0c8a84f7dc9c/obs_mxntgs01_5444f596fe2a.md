---
type: discovery
title: Himalaya CLI environment inspection
description: Checking installation, version, and configuration for Himalaya mail client
resource: agentmemory://observation/obs_mxntgs01_5444f596fe2a
tags: ["himalaya mail client", "IMAP/SMTP configuration", "TOML configuration", "email account management", "discovery"]
timestamp: 2026-12-14T22:00:40.897540+00:00
source: agentmemory
session_id: local-db384c23046bb1617ce468be4b2b4e079248e61b775b0f0463fa0c8a84f7dc9c
importance: 3
confidence: 1
---
# Summary

The agent inspected the Himalaya mail client installation and its configuration file. This reveals the available email accounts, server settings, and mailbox aliases used by the system.

## Facts
- Himalaya version v2.1.0 is installed at /opt/homebrew/bin/himalaya
- Configuration is located at ~/.config/himalaya/config.toml
- Configured accounts: [accounts.default] (davec@mac.com) and [accounts.gmail] (davec@carltontc.com)
- Default account uses imaps://imap.mail.me.com:993 and smtp://smtp.mail.me.com:587
- Gmail account uses imaps://imap.gmail.com:993 and smtp://smtp.gmail.com:587

## Concepts
- himalaya mail client
- IMAP/SMTP configuration
- TOML configuration
- email account management

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
