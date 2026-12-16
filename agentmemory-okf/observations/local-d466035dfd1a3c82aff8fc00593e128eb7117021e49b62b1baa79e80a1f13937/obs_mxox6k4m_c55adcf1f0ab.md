---
type: CommandRun
title: Verify Gmail IMAP Inbox Access
description: Testing IMAP connectivity via Python script
resource: agentmemory://observation/obs_mxox6k4m_c55adcf1f0ab
tags: ["IMAP", "Python imaplib", "Gmail App Passwords", "environment variable management", "commandrun"]
timestamp: 2026-12-15T16:32:28.774413+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 5
confidence: 1
---
# Summary

The agent executed a shell command containing an inline Python script to test IMAP connectivity for the user's Gmail account. This confirms that the application password retrieved from the environment file is valid and the IMAP server is reachable.

## Facts
- Used credentials from ~/.hermes/.env (GMAIL_APP_PW)
- Connected to imap.gmail.com using imaplib
- Account: davec@carltontc.com
- IMAP 'INBOX' was successfully verified to exist

## Concepts
- IMAP
- Python imaplib
- Gmail App Passwords
- environment variable management

## Files
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
