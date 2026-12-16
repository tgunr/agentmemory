---
type: CommandRun
title: Search Gmail via IMAP
description: Python script execution to retrieve specific test emails
resource: agentmemory://observation/obs_mxox64dz_1c9cdabbc6a9
tags: ["IMAP", "Python imaplib", "Email parsing", "Environment variable extraction", "commandrun"]
timestamp: 2026-12-15T16:32:08.375211+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 4
confidence: 1
---
# Summary

A Python script was executed via the terminal to query a Gmail account for test messages. This confirms the ability to programmatically access and parse email headers via IMAP for verification purposes.

## Facts
- Used imaplib to connect to imap.gmail.com
- Extracted GMAIL_APP_PW from ~/.hermes/.env
- Searched for emails with subject "macOS mail test" since 2026-12-15
- Retrieved three matching emails with specific Message-IDs and timestamps

## Concepts
- IMAP
- Python imaplib
- Email parsing
- Environment variable extraction

## Files
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_
