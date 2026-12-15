---
type: CommandRun
title: Inspect Himalaya configuration
description: Verifying installed version and email account settings
resource: agentmemory://observation/obs_mxolc6kj_9f1967e02609
tags: ["CLI configuration", "IMAP/SMTP configuration", "environment variable injection", "himalaya", "commandrun"]
timestamp: 2026-12-15T11:00:55.747734+00:00
source: agentmemory
session_id: local-89fa554ae3dcddd199c44c8b456b713db13f310d25e94a64a6a9d9d977bdabee
importance: 4
confidence: 1
---
# Summary

The user ran a diagnostic command to check the Himalaya CLI version and inspect its configuration. This revealed the account setup and how credentials are being securely fetched from an external .env file.

## Facts
- Himalaya version 2.1.0 is installed at /opt/homebrew/bin/himalaya
- Config file located at ~/.config/himalaya/config.toml
- Accounts configured: 'default' (davec@mac.com) and 'gmail' (davec@carltontc.com)
- Passwords are dynamically retrieved from $HOME/.hermes/.env via bash commands
- IMAP/SMTP servers use imaps://imap.mail.me.com and imaps://imap.gmail.com

## Concepts
- CLI configuration
- IMAP/SMTP configuration
- environment variable injection
- himalaya

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_
