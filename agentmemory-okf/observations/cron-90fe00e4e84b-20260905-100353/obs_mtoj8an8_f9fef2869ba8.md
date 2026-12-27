---
type: FileRead
title: Read send_email function in backup-check script
description: Lines 93-122 of backup-check-monthly.py
resource: agentmemory://observation/obs_mtoj8an8_f9fef2869ba8
tags: ["Python subprocess email sending", "himalaya email client", "sendmail fallback", "Gmail app password / 2FA handling", "fileread"]
timestamp: 2026-09-05T15:23:05.807088+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 3
confidence: 1
---
# Summary

Read the send_email function from a backup monitoring script. The function attempts to send email via himalaya CLI first, and falls back to sendmail if himalaya fails or returns Gmail auth errors. This is part of a monthly backup check notification system.

## Facts
- File path: /Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py
- Total lines: 186, file size: 9886 bytes
- Shown lines 93-122, truncated; next offset 123
- send_email() tries himalaya first, falls back to macOS sendmail
- Himalaya config path: ~/.config/himalaya/config.toml
- Default EMAIL_TO: davec@polymicro.net, EMAIL_FROM: backup-check@hermes
- Detects Gmail 534/second-factor auth errors to trigger fallback

## Concepts
- Python subprocess email sending
- himalaya email client
- sendmail fallback
- Gmail app password / 2FA handling

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 3 · Confidence: 1_
