---
type: CommandRun
title: Inspect himalaya configuration and accounts
description: Checking email client installation and account settings
resource: agentmemory://observation/obs_mttigiy7_395ccfa24059
tags: ["himalaya email client", "IMAP", "SMTP", "CLI configuration", "command-based authentication", "commandrun"]
timestamp: 2026-09-09T03:00:21.101898+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_220010
importance: 4
confidence: 1
---
# Summary

The user executed commands to verify the presence of the himalaya CLI and inspect its configuration. The output reveals a configured Gmail account using IMAP and SMTP via command-based authentication.

## Facts
- himalaya is installed at /opt/homebrew/bin/himalaya
- A 'default' account is configured with IMAP and SMTP backends
- IMAP host: imap.gmail.com (port 993, TLS)
- SMTP host: smtp.gmail.com (port 587, start-tls)
- Authentication uses an external command (auth.cmd) for passwords
- Email address: davec@polymicro.net

## Concepts
- himalaya email client
- IMAP
- SMTP
- CLI configuration
- command-based authentication

## Files
- `~/.config/himalaya/config.toml`

_Importance: 4 · Confidence: 1_
