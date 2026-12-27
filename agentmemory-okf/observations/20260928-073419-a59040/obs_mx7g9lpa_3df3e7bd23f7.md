---
type: CommandRun
title: Viewed himalaya email config with redacted secrets
description: Terminal sed command on ~/.config/himalaya/config.toml
resource: agentmemory://observation/obs_mx7g9lpa_3df3e7bd23f7
tags: ["email client configuration", "IMAP/SMTP", "himalaya", "secret redaction", "commandrun"]
timestamp: 2026-12-03T11:06:52.318270+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the himalaya email client configuration, using sed to mask any password, secret, or token values. The output reveals a Gmail-backed account (davec@polymicro.net) named "Backup System" with IMAP and SMTP settings, useful for understanding the backup system's email transport configuration.

## Facts
- Ran sed to redact password/secret/token values from ~/.config/himalaya/config.toml
- Account email: davec@polymicro.net, display name: Backup System, default: true
- IMAP server: imaps://imap.gmail.com:993, SASL plain username davec@polymicro.net
- SMTP server: smtp://smtp.gmail.com:587, starttls true, SASL plain username davec@polymicro.net
- Mailbox aliases: sent = "[Gmail]/Sent Mail", inbox = "INBOX"
- Command exited 0 with no error; passwords shown as <redacted>

## Concepts
- email client configuration
- IMAP/SMTP
- himalaya
- secret redaction

## Files
- `~/.config/himalaya/config.toml`

_Importance: 4 · Confidence: 1_
