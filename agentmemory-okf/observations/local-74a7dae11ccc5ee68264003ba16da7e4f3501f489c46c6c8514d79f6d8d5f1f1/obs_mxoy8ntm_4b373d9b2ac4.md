---
type: file_write
title: Create alias probe script
description: Writing a Python script to monitor Gmail via IMAP
resource: agentmemory://observation/obs_mxoy8ntm_4b373d9b2ac4
tags: ["IMAP", "Python imaplib", "msmtp configuration", "email polling", "file_write"]
timestamp: 2026-12-15T17:02:06.490699+00:00
source: agentmemory
session_id: local-74a7dae11ccc5ee68264003ba16da7e4f3501f489c46c6c8514d79f6d8d5f1f1
importance: 4
confidence: 1
---
# Summary

A diagnostic script was written to /tmp/aliasprobe.py to verify email alias functionality by polling an inbox for a specific subject line. It automates credential retrieval from existing msmtp configuration.

## Facts
- Script uses imaplib to connect to imap.gmail.com
- Credentials are extracted from ~/.msmtprc using regex
- Script polls the INBOX for 180 seconds looking for SUBJECT "Alias probe from iCloud"
- The script fetches and prints headers of the matching email

## Concepts
- IMAP
- Python imaplib
- msmtp configuration
- email polling

## Files
- `/tmp/aliasprobe.py`

_Importance: 4 · Confidence: 1_
