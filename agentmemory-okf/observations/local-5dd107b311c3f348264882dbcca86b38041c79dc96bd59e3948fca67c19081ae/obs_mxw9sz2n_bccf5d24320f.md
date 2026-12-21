---
type: CommandRun
title: Read Himalaya email client configuration
description: Inspected ~/.config/himalaya/config.toml via sed with redactions
resource: agentmemory://observation/obs_mxw9sz2n_bccf5d24320f
tags: ["Himalaya email client config", "IMAP/SMTP account configuration", "app password", "environment variable credential retrieval", "commandrun"]
timestamp: 2026-12-20T20:00:13.199205+00:00
source: agentmemory
session_id: local-5dd107b311c3f348264882dbcca86b38041c79dc96bd59e3948fca67c19081ae
importance: 4
confidence: 1
---
# Summary

A terminal command displayed the Himalaya email client config, revealing two configured mail accounts (iCloud default and Gmail) plus one disabled account. Passwords are fetched at runtime from shell environment files rather than stored in plaintext. This documents the email infrastructure and credential retrieval pattern.

## Facts
- Command read first 120 lines of ~/.config/himalaya/config.toml with passwords/tokens/secrets redacted
- Default account: davec@mac.com (iCloud), IMAP imaps://imap.mail.me.com:993, SMTP smtp://smtp.mail.me.com:587
- Second account: davec@carltontc.com (Gmail via App Password), IMAP imaps://imap.gmail.com:993, SMTP smtp://smtp.gmail.com:587
- Gmail credentials read from $HOME/.hermes/.env via GMAIL_APP_PW grep command
- Account davec@polymicro.net is disabled; its Google App Password was rejected
- Command exited with code 0, no error

## Concepts
- Himalaya email client config
- IMAP/SMTP account configuration
- app password
- environment variable credential retrieval

## Files
- `~/.config/himalaya/config.toml`
- `$HOME/.hermes/.env`

_Importance: 4 · Confidence: 1_
