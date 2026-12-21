---
type: FileRead
title: Read himalaya email CLI config (IMAP/SMTP account setup)
description: Located at ~/.config/himalaya/config.toml; contains Gmail account with credentials
resource: agentmemory://observation/obs_mtr4stz1_ba85ba9de97b
tags: ["himalaya CLI config", "IMAP/SMTP email setup", "TOML configuration", "Gmail app password auth", "plaintext credential exposure", "TLS/STARTTLS encryption", "fileread"]
timestamp: 2026-09-07T11:02:28.279877+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_060022
importance: 5
confidence: 1
---
# Summary

The agent inspected the himalaya email CLI configuration to understand the account and backend setup. The config defines a single default Gmail account using IMAP on port 993 with TLS for reading and SMTP on port 587 with STARTTLS for sending, with aliases mapping sent/inbox to Gmail folders. Notably, the auth commands echo a plaintext app password from within the config file, which is a security concern worth flagging if the file is ever shared or committed.

## Facts
- Config found at ~/.config/himalaya/config.toml (no fallback search needed, exit code 0)
- Single account [accounts.default]: email davec@polymicro.net, display-name "Backup System", default = true
- Mailbox aliases: sent = "[Gmail]/Sent Mail", inbox = "INBOX"
- IMAP backend: imap.gmail.com:993, encryption.type = tls, login davec@polymicro.net, auth.type = password
- SMTP send backend: smtp.gmail.com:587, encryption.type = start-tls, same login, auth.type = password
- Both auth.cmd fields use `echo` to supply a Gmail app password in plaintext (secret redacted)
- Plaintext app password is embedded directly in the config file — credential hygiene risk

## Concepts
- himalaya CLI config
- IMAP/SMTP email setup
- TOML configuration
- Gmail app password auth
- plaintext credential exposure
- TLS/STARTTLS encryption

## Files
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
