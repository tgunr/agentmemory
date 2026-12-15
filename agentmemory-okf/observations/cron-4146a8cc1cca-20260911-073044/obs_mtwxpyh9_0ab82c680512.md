---
type: CommandRun
title: Inspect himalaya configuration and accounts
description: Checking email client installation and account settings
resource: agentmemory://observation/obs_mtwxpyh9_0ab82c680512
tags: ["himalaya email client", "IMAP", "SMTP", "TOML configuration", "commandrun"]
timestamp: 2026-09-11T12:30:53.899538+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_073044
importance: 3
confidence: 1
---
# Summary

The user ran a diagnostic command to verify the himalaya email client installation, its current account list, and its configuration file. This confirms the system is configured to use Gmail via IMAP and SMTP with automated password handling.

## Facts
- himalaya is installed at /opt/homebrew/bin/himalaya
- Default account is 'default' using IMAP/SMTP via Gmail
- IMAP host: imap.gmail.com (port 993, TLS)
- SMTP host: smtp.gmail.com (port 587, STARTTLS)
- Login email: davec@polymicro.net
- Authentication uses a command-based password retrieval mechanism

## Concepts
- himalaya email client
- IMAP
- SMTP
- TOML configuration

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 3 · Confidence: 1_
