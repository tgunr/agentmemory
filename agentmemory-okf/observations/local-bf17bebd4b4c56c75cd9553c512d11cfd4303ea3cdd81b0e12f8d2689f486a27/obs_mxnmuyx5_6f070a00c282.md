---
type: file_edit
title: Update himalaya documentation
description: Refining troubleshooting guides for himalaya and IMAP credentials
resource: agentmemory://observation/obs_mxnmuyx5_6f070a00c282
tags: ["IMAP authentication", "himalaya CLI", "secret management", "App Passwords", "troubleshooting guide", "file_edit"]
timestamp: 2026-12-14T18:55:45.737259+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 5
confidence: 1
---
# Summary

The documentation for himalaya was patched to reflect breaking changes in subcommands and to provide robust troubleshooting patterns for IMAP authentication and secret management.

## Facts
- Updated himalaya command guidance: the 'folder' subcommand was dropped; use 'himalaya --help' or direct imaplib calls instead.
- Added diagnostic steps for IMAP AUTHENTICATE PLAIN errors, emphasizing account probing via python imaplib/smtplib.
- Added security guidance regarding Google App Passwords and avoiding plaintext secrets in 'password.command'.

## Concepts
- IMAP authentication
- himalaya CLI
- secret management
- App Passwords
- troubleshooting guide

## Files
- `references/himalaya.md`

_Importance: 5 · Confidence: 1_
