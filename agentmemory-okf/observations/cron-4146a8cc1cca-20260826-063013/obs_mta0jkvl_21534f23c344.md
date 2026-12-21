---
type: FileRead
title: himalaya email client config read
description: /Users/davec/.config/himalaya/config.toml
resource: agentmemory://observation/obs_mta0jkvl_21534f23c344
tags: ["email client configuration", "SMTP authentication", "himalaya", "fileread"]
timestamp: 2026-08-26T11:31:13.134504+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260826_063013
importance: 5
confidence: 1
---
# Summary

Read the himalaya email configuration file, which defines a default account using Gmail SMTP for sending with password-based auth via a command that echoes a credential string. Documented comments note that himalaya cannot save to the Sent folder without an IMAP backend, so the backup-check script falls back to local sendmail delivery when SMTP sending succeeds but IMAP saving fails.

## Facts
- Account: default, email davec@polymicro.net, display-name "Backup System", default = true
- Send backend: SMTP, host smtp.gmail.com, port 587, encryption start-tls
- Login: davec@polymicro.net, auth.type password, auth.cmd echoes "ogzvkjjlculzmlcv"
- Notes: himalaya fails with "cannot add message" when no IMAP backend configured for Sent folder; SMTP auth verified working; backup-check script falls back to local sendmail
- File: 18 lines, 598 bytes, not truncated

## Concepts
- email client configuration
- SMTP authentication
- himalaya

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
