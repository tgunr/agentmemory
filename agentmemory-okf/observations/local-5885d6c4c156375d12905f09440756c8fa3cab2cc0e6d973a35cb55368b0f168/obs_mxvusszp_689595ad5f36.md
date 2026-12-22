---
type: CommandRun
title: Verified himalaya v2.1.0 and configured email accounts
description: Ran himalaya --version and account list to check CLI capabilities and mail backends
resource: agentmemory://observation/obs_mxvusszp_689595ad5f36
tags: ["himalaya CLI", "email account configuration", "IMAP SMTP", "JMAP Gmail msgraph maildir pimdir", "commandrun"]
timestamp: 2026-12-20T13:00:11.062169+00:00
source: agentmemory
session_id: local-5885d6c4c156375d12905f09440756c8fa3cab2cc0e6d973a35cb55368b0f168
importance: 4
confidence: 1
---
# Summary

The terminal command checked the installed himalaya email CLI version and listed available email accounts. This confirmed the environment supports IMAP/SMTP email operations via both a default account and a Gmail account.

## Facts
- himalaya version v2.1.0 with features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Build target: macos aarch64, git rev unknown
- Two accounts configured: 'default' (backends imap, smtp, default=yes) and 'gmail' (backends imap, smtp)

## Concepts
- himalaya CLI
- email account configuration
- IMAP SMTP
- JMAP Gmail msgraph maildir pimdir

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
