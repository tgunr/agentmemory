---
type: FileRead
title: Himalaya config read: default SMTP account, no IMAP backend
description: Reads ~/.config/himalaya/config.toml for the default "Backup System" account
resource: agentmemory://observation/obs_mta1nx3y_4da5d0069b18
tags: ["himalaya mail client configuration", "SMTP send backend", "STARTTLS on port 587", "Gmail SMTP authentication", "IMAP Sent folder save failure", "sendmail fallback", "backup-check notification script", "fileread"]
timestamp: 2026-08-26T12:02:35.225208+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260826_070051
importance: 5
confidence: 1
---
# Summary

The agent read the himalaya mail client configuration to inspect the default account's SMTP send backend, which points at smtp.gmail.com:587 with start-tls and a password-based auth command (credential redacted). The config documents a known limitation: without an IMAP backend, himalaya cannot save to the Sent folder and errors with "cannot add message", so the backup-check script falls back to local sendmail for delivery. This explains why the mail-sending path works despite the Sent-folder failure.

## Facts
- Config path: /Users/davec/.config/himalaya/config.toml (18 lines, 598 bytes)
- [accounts.default]: email = "davec@polymicro.net", display-name = "Backup System", default = true
- [accounts.default.message.send.backend]: type = "smtp", host = "smtp.gmail.com", port = 587, encryption.type = "start-tls"
- SMTP login = "davec@polymicro.net", auth.type = "password", auth.cmd echoes a stored Gmail app password (value redacted — secret)
- Comment notes himalaya fails with "cannot add message" when no IMAP backend is configured for saving to the Sent folder
- SMTP auth itself works, verified via --debug: TLS handshake + login succeed
- The backup-check script falls back to local sendmail in this case, which delivers fine

## Concepts
- himalaya mail client configuration
- SMTP send backend
- STARTTLS on port 587
- Gmail SMTP authentication
- IMAP Sent folder save failure
- sendmail fallback
- backup-check notification script

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
