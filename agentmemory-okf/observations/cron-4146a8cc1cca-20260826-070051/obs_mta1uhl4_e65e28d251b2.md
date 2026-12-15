---
type: file_write
title: Create email scraping script
description: Writing /tmp/hermes-allmail.py for IMAP processing
resource: agentmemory://observation/obs_mta1uhl4_e65e28d251b2
tags: ["IMAP", "email parsing", "timestamp synchronization", "Python imaplib", "file_write"]
timestamp: 2026-08-26T12:07:41.698833+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260826_070051
importance: 5
confidence: 1
---
# Summary

A Python script was created to poll a Gmail account via IMAP for new messages. It specifically targets the '[Gmail]/All Mail' folder and filters for updates occurring after a specific timestamp.

## Facts
- Uses imaplib to connect to imap.gmail.com
- Filters emails since 2026-08-17 using SINCE criterion
- Compares message timestamps against a hardcoded PREV threshold (2026-08-26T11:40:40Z)
- Iterates through [Gmail]/All Mail folders
- Extracts UID, ISO timestamp, Sender (truncated), and Subject (truncated)

## Concepts
- IMAP
- email parsing
- timestamp synchronization
- Python imaplib

## Files
- `/tmp/hermes-allmail.py`

_Importance: 5 · Confidence: 1_
