---
type: FileRead
title: Read Himalaya email client configuration
description: Inspecting ~/.config/himalaya/config.toml
resource: agentmemory://observation/obs_mts338tr_5df8585c2b5a
tags: ["email configuration", "IMAP", "SMTP", "himalaya config", "fileread"]
timestamp: 2026-09-08T03:02:21.034401+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_220042
importance: 3
confidence: 1
---
# Summary

The user retrieved the configuration for the Himalaya email client. This reveals the IMAP/SMTP server settings and mailbox aliases used for the default account.

## Facts
- Account: davec@polymicro.net (Backup System)
- IMAP host: imap.gmail.com on port 993 (TLS)
- SMTP host: smtp.gmail.com on port 587 (STARTTLS)
- Authentication uses password via auth.cmd

## Concepts
- email configuration
- IMAP
- SMTP
- himalaya config

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
