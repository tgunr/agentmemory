---
type: FileRead
title: Himalaya email config: SMTP-only account, no IMAP backend
description: Read ~/.config/himalaya/config.toml for the default backup-notification account
resource: agentmemory://observation/obs_mtbmedff_3a0510163e33
tags: ["himalaya CLI configuration", "SMTP", "START-TLS", "IMAP Sent folder", "sendmail fallback", "credential in config file", "email configuration", "fileread"]
timestamp: 2026-08-27T14:30:47.926804+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_093011
importance: 5
confidence: 1
---
# Summary

Read the himalaya TOML config for the "Backup System" account, which sends via Gmail SMTP with START-TLS on port 587 and password auth supplied by an inline shell command. The only configured backend is SMTP, so himalaya errors with "cannot add message" when it tries to save the sent message to a Sent folder; the backup-check script therefore falls back to local sendmail. The embedded plaintext credential is a security concern worth rotating/moving to a secret store.

## Facts
- Default account is [accounts.default] with email davec@polymicro.net, display-name "Backup System", default = true
- Send backend: type = "smtp", host = "smtp.gmail.com", port = 587, encryption.type = "start-tls", login = "davec@polymicro.net", auth.type = "password"
- auth.cmd is an inline echo of a hardcoded secret (redacted); credential is stored in plaintext in this config file
- Comment states himalaya fails with "cannot add message" when no IMAP backend is configured for the Sent folder save
- Comment notes SMTP auth itself works, verified via --debug (TLS handshake + login succeed)
- Backup-check script falls back to local sendmail in this failure case, which delivers fine
- File is 18 lines / 598 bytes, not truncated

## Concepts
- himalaya CLI configuration
- SMTP
- START-TLS
- IMAP Sent folder
- sendmail fallback
- credential in config file
- email configuration

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
