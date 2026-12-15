---
type: CommandRun
title: Inspect himalaya binary and configuration
description: Checking version and SMTP/account configuration
resource: agentmemory://observation/obs_mtczod1q_8f9a45106425
tags: ["SMTP configuration", "IMAP backend", "himalaya client", "TOML configuration", "commandrun"]
timestamp: 2026-08-28T13:30:15.180468+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_083000
importance: 5
confidence: 1
---
# Summary

The command inspected the installed himalaya version and its configuration file. It revealed the SMTP backend settings and documented a known limitation where the absence of an IMAP backend prevents message saving, requiring a fallback to sendmail.

## Facts
- himalaya binary located at /opt/homebrew/bin/himalaya
- himalaya version: v1.1.0 with smtp, wizard, pgp-commands, imap, maildir, and sendmail features
- Default account is davec@polymicro.net using smtp.gmail.com via start-tls on port 587
- SMTP authentication uses a command-based password mechanism via auth.cmd
- Known issue: himalaya fails with "cannot add message" if no IMAP backend is configured for the Sent folder

## Concepts
- SMTP configuration
- IMAP backend
- himalaya client
- TOML configuration

## Files
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
