---
type: discovery
title: Inspect Himalaya email client configuration
description: Checking installed version and account settings
resource: agentmemory://observation/obs_mxofywkf_8d497c65a487
tags: ["himalaya email client", "imap configuration", "smtp configuration", "TOML configuration", "discovery"]
timestamp: 2026-12-15T08:30:38.175455+00:00
source: agentmemory
session_id: local-1aea634bef6d505f9a6600cfa40b67eca30afa11bf28c863e9ae162d558cf0f0
importance: 3
confidence: 1
---
# Summary

The user ran a diagnostic command to inspect the Himalaya email client environment. This provided the version, binary path, configuration structure, and list of configured mail accounts.

## Facts
- Himalaya version 2.1.0 is installed via Homebrew at /opt/homebrew/bin/himalaya
- Two accounts configured: 'default' (iCloud/me.com) and 'gmail' (Google)
- Default account 'default' uses imaps://imap.mail.me.com:993 and smtp://smtp.mail.me.com:587
- Gmail account uses imaps://imap.gmail.com:993 and smtp://smtp.gmail.com:587
- Config file located at ~/.config/himalaya/config.toml

## Concepts
- himalaya email client
- imap configuration
- smtp configuration
- TOML configuration

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
