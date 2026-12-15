---
type: CommandRun
title: Inspect Himalaya configuration
description: Checking ~/.config/himalaya/config.toml for mail account settings
resource: agentmemory://observation/obs_mts9gek4_c7f37c596e20
tags: ["IMAP", "SMTP", "TLS", "start-tls", "himalaya config", "mail client configuration", "commandrun"]
timestamp: 2026-09-08T06:00:32.682887+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_010010
importance: 3
confidence: 1
---
# Summary

The user executed a command to verify if the Himalaya mail client configuration exists and to read its contents. The configuration reveals IMAP and SMTP settings for a Gmail account, including specific mailbox aliases and authentication commands.

## Facts
- Himalaya configuration exists at ~/.config/himalaya/config.toml
- Default account is davec@polymicro.net using IMAP (imap.gmail.com, port 993, TLS)
- SMTP backend is configured for smtp.gmail.com on port 587 with start-tls
- Authentication uses a command-based password retrieval mechanism via echo
- Mailbox aliases are set: sent=[Gmail]/Sent Mail, inbox=INBOX

## Concepts
- IMAP
- SMTP
- TLS
- start-tls
- himalaya config
- mail client configuration

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
