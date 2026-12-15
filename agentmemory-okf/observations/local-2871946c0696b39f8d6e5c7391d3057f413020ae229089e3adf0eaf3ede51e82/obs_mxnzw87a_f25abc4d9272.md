---
type: CommandRun
title: Inspect Himalaya CLI installation and configuration
description: Verifying himalaya version and account settings
resource: agentmemory://observation/obs_mxnzw87a_f25abc4d9272
tags: ["CLI configuration", "Email protocols (IMAP/SMTP)", "Himalaya email client", "TOML configuration", "commandrun"]
timestamp: 2026-12-15T01:00:39.430474+00:00
source: agentmemory
session_id: local-2871946c0696b39f8d6e5c7391d3057f413020ae229089e3adf0eaf3ede51e82
importance: 3
confidence: 1
---
# Summary

The user executed a multi-part shell command to locate the himalaya binary, check its version, list configuration directory contents, and inspect the config.toml file. This was done to establish the current state of the email client configuration and verify the environment.

## Facts
- Himalaya version: v2.1.0 (build: macos aarch64)
- Binary location: /opt/homebrew/bin/himalaya
- Configuration file exists at ~/.config/himalaya/config.toml
- Accounts configured: [accounts.default] (davec@mac.com) and [accounts.gmail] (davec@carltontc.com)
- IMAP/SMTP servers: imaps://imap.mail.me.com:993 and smtp://smtp.mail.me.com:587; imaps://imap.gmail.com:993 and smtp://smtp.gmail.com:587

## Concepts
- CLI configuration
- Email protocols (IMAP/SMTP)
- Himalaya email client
- TOML configuration

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
