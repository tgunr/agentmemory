---
type: FileRead
title: Read Himalaya configuration
description: Inspecting ~/.config/himalaya/config.toml
resource: agentmemory://observation/obs_mxo8luj3_01aa54d1a770
tags: ["TOML configuration", "IMAP/SMTP", "credential management", "himalaya", "fileread"]
timestamp: 2026-12-15T05:04:31.695471+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 3
confidence: 1
---
# Summary

The user read the Himalaya mail client configuration file to understand the account setup and credential management strategy. The file uses shell commands to extract sensitive passwords from a local environment file.

## Facts
- The configuration defines two email accounts: 'default' (iCloud/me.com) and 'gmail'.
- Passwords for both accounts are retrieved dynamically via bash commands from $HOME/.hermes/.env.
- iCloud settings use imaps://imap.mail.me.com:993 and smtp://smtp.mail.me.com:587.
- Gmail settings use imaps://imap.gmail.com:993 and smtp://smtp.gmail.com:587.
- Mailbox aliases for Gmail use specific Gmail paths like '[Gmail]/Sent Mail'.

## Concepts
- TOML configuration
- IMAP/SMTP
- credential management
- himalaya

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
