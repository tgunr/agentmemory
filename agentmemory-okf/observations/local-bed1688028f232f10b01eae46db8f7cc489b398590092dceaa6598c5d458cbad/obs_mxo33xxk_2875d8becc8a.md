---
type: discovery
title: Inspect Himalaya CLI installation and configuration
description: Checking version, paths, and account settings for the Himalaya mail client
resource: agentmemory://observation/obs_mxo33xxk_2875d8becc8a
tags: ["CLI configuration", "IMAP/SMTP", "himalaya mail client", "toml configuration", "discovery"]
timestamp: 2026-12-15T02:30:38.216038+00:00
source: agentmemory
session_id: local-bed1688028f232f10b01eae46db8f7cc489b398590092dceaa6598c5d458cbad
importance: 3
confidence: 1
---
# Summary

The user executed a compound command to verify the Himalaya CLI installation and inspect its configuration. This revealed the binary version, existing config files, and the specific IMAP/SMTP server settings for both the default iCloud account and a secondary Gmail account.

## Facts
- Himalaya version v2.1.0 is installed at /opt/homebrew/bin/himalaya
- Configuration is located at ~/.config/himalaya/config.toml
- Two accounts configured: [accounts.default] (iCloud/me.com) and [accounts.gmail] (Gmail)
- iCloud uses imaps://imap.mail.me.com:993 and smtp://smtp.mail.me.com:587
- Gmail uses imaps://imap.gmail.com:993 and smtp://smtp.gmail.com:587

## Concepts
- CLI configuration
- IMAP/SMTP
- himalaya mail client
- toml configuration

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
