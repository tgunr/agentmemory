---
type: CommandRun
title: Inspected Himalaya email client config
description: Read ~/.config/himalaya/config.toml via terminal
resource: agentmemory://observation/obs_mx7fvahj_62c5fbeab588
tags: ["Himalaya email client configuration", "IMAP/SMTP Gmail account setup", "plaintext credential in auth.cmd", "commandrun"]
timestamp: 2026-12-03T10:55:44.599368+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

A terminal command listed and printed the Himalaya email client configuration. The file defines a default Gmail account (IMAP/SMTP) for davec@polymicro.net with password authentication through auth.cmd, which embeds a plaintext credential that was removed from this record. This reveals how the backup system sends and receives email.

## Facts
- Command: ls -la ~/.config/himalaya/ 2>&1; echo ---; cat ~/.config/himalaya/config.toml 2>&1 | head -80
- Config file exists at ~/.config/himalaya/config.toml, mode 0600, owned by davec:staff
- Account email: davec@polymicro.net, display-name: Backup System, default: true
- IMAP backend: imap.gmail.com:993 with TLS encryption, login davec@polymicro.net, password auth via auth.cmd
- SMTP send backend: smtp.gmail.com:587 with start-tls encryption, same login and password auth via auth.cmd
- Mailbox aliases: sent = "[Gmail]/Sent Mail", inbox = "INBOX"
- auth.cmd contains a plaintext password echo; value stripped as a secret
- Command completed successfully with exit code 0

## Concepts
- Himalaya email client configuration
- IMAP/SMTP Gmail account setup
- plaintext credential in auth.cmd

## Files
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
