---
type: FileRead
title: Read Himalaya configuration
description: Inspecting /Users/davec/.config/himalaya/config.toml
resource: agentmemory://observation/obs_mtcxjj53_87af7549f246
tags: ["SMTP configuration", "TOML configuration", "IMAP backend limitation", "himalaya config", "fileread"]
timestamp: 2026-08-28T12:30:30.564333+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_073008
importance: 3
confidence: 1
---
# Summary

The user read the Himalaya email client configuration file. This reveals the SMTP settings and a known limitation regarding the lack of IMAP backend for sent message storage.

## Facts
- Default account email is davec@polymicro.net
- SMTP backend uses smtp.gmail.com on port 587 with start-tls
- Auth is handled via a shell command: echo 'ogzvkjjlculzmlcv'
- Himalaya currently fails to save to 'Sent' folder if no IMAP backend is configured

## Concepts
- SMTP configuration
- TOML configuration
- IMAP backend limitation
- himalaya config

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
