---
type: CommandRun
title: Himalaya email client config inspected
description: Terminal listed and grepped ~/.config/himalaya/config.toml
resource: agentmemory://observation/obs_mtoj4r8v_182d607def48
tags: ["email client configuration", "IMAP", "SMTP", "Himalaya", "commandrun"]
timestamp: 2026-09-05T15:20:20.715577+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the Himalaya email client configuration file, revealing IMAP and SMTP account settings for Gmail servers. The default account uses password authentication with credentials supplied through auth.cmd; sensitive values were removed from this record.

## Facts
- Config file exists at /Users/davec/.config/himalaya/config.toml, mode -rw-------, 496 bytes, owned by davec:staff
- Default account [accounts.default] is marked default = true
- IMAP backend: host imap.gmail.com, port 993, login davec@polymicro.net, auth.type password
- SMTP send backend: host smtp.gmail.com, port 587, login davec@polymicro.net, auth.type password
- Auth credentials via auth.cmd were present in output but stripped as secrets

## Concepts
- email client configuration
- IMAP
- SMTP
- Himalaya

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
