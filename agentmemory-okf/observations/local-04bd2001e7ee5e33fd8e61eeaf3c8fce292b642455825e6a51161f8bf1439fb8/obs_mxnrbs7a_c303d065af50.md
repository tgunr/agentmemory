---
type: FileRead
title: Inspect Himalaya Mail Configuration
description: Listing and reading ~/.config/himalaya/config.toml
resource: agentmemory://observation/obs_mxnrbs7a_c303d065af50
tags: ["mail client configuration", "TOML configuration", "IMAP/SMTP setup", "credential management", "himalaya config", "fileread"]
timestamp: 2026-12-14T21:00:48.646956+00:00
source: agentmemory
session_id: local-04bd2001e7ee5e33fd8e61eeaf3c8fce292b642455825e6a51161f8bf1439fb8
importance: 4
confidence: 1
---
# Summary

The user inspected the Himalaya mail client configuration to understand account setups and credential retrieval methods. The configuration uses shell commands to extract passwords from a hidden .env file for both iCloud and Gmail accounts.

## Facts
- Configuration file found at ~/.config/himalaya/config.toml
- Config contains two accounts: [accounts.default] (iCloud) and [accounts.gmail] (Gmail)
- Passwords are retrieved via bash commands from $HOME/.hermes/.env
- iCloud IMAP server: imaps://imap.mail.me.com:993
- Gmail IMAP server: imaps://imap.gmail.com:993

## Concepts
- mail client configuration
- TOML configuration
- IMAP/SMTP setup
- credential management
- himalaya config

## Files
- `~/.config/himalaya/config.toml`

_Importance: 4 · Confidence: 1_
