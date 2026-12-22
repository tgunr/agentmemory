---
type: CommandRun
title: Inspected Himalaya email account configuration
description: Terminal command listing accounts and default account config
resource: agentmemory://observation/obs_mxy6fut9_e697df9c9286
tags: ["Himalaya email client", "IMAP/SMTP configuration", "iCloud email", "commandrun"]
timestamp: 2026-12-22T04:01:34.653298+00:00
source: agentmemory
session_id: local-0642ac7123d73f632d861321f3f0333db3ba6f7aa95c5e8adb050a4ced389897
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list Himalaya email accounts and inspect the default account configuration. The output confirmed two accounts exist, with "default" set as primary using davec@mac.com via iCloud IMAP/SMTP servers. The password was redacted during display to avoid exposing credentials.

## Facts
- Himalaya has two accounts: "default" (IMAP/SMTP, marked default) and "gmail" (IMAP/SMTP)
- Default account email is davec@mac.com with display name "Dave"
- IMAP server configured as imaps://imap.mail.me.com:993 (iCloud)
- Config file located at ~/.config/himalaya/config.toml
- Password field was redacted in output for security
- Command completed successfully with exit code 0

## Concepts
- Himalaya email client
- IMAP/SMTP configuration
- iCloud email

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
