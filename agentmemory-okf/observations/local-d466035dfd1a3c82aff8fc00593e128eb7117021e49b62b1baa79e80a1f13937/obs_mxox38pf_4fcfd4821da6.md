---
type: CommandRun
title: IMAP email search via Python
description: Searching Gmail for specific subject lines
resource: agentmemory://observation/obs_mxox38pf_4fcfd4821da6
tags: ["IMAP", "Python imaplib", "email header parsing", "SMTP", "commandrun"]
timestamp: 2026-12-15T16:29:54.003955+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 3
confidence: 1
---
# Summary

A Python script was executed via terminal to inspect recent emails matching the 'mail test' subject. This was used to verify email delivery and header information for specific test messages.

## Facts
- Used imaplib to connect to imap.gmail.com
- Retrieved credentials from ~/.hermes/.env
- Searched '[Gmail]/All Mail' and 'INBOX' for subject 'mail test'
- Found 4 matches in '[Gmail]/All Mail' including 'IPv6 Certification Mail Test' and 'macOS mail test'
- Extracted Message-ID, Delivered-To, To, and Received headers

## Concepts
- IMAP
- Python imaplib
- email header parsing
- SMTP

## Files
- `~/.hermes/.env`

_Importance: 3 · Confidence: 1_
