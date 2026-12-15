---
type: FileRead
title: Read himalaya configuration
description: /Users/davec/.config/himalaya/config.toml
resource: agentmemory://observation/obs_mtd2wixq_bbce811bbf63
tags: ["SMTP configuration", "TOML configuration", "STARTTLS", "himalaya config", "fileread"]
timestamp: 2026-08-28T15:00:34.908782+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_100004
importance: 3
confidence: 1
---
# Summary

The user read the Himalaya email client configuration file. This reveals the SMTP settings and a known limitation regarding the lack of IMAP support for the Sent folder.

## Facts
- Default account email is davec@polymicro.net
- SMTP backend uses smtp.gmail.com on port 587 with start-tls
- Authentication is performed via a command: echo 'ogzvkjjlculzmlcv'
- Himalaya currently fails to save to Sent folder if no IMAP backend is configured

## Concepts
- SMTP configuration
- TOML configuration
- STARTTLS
- himalaya config

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
