---
type: file_write
title: Python IMAP email fetcher written to /tmp/hermes-fetch-body.py
description: Tool: write_file
resource: agentmemory://observation/obs_mtcsarzt_34d9a6a4262c
tags: ["IMAP email fetching", "Python imaplib", "credential extraction from config", "file_write"]
timestamp: 2026-08-28T10:03:44.053377+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_050043
importance: 5
confidence: 1
---
# Summary

A Python script was written to /tmp/hermes-fetch-body.py that automates fetching email bodies from Gmail via IMAP. It reads the account password from a Himalaya config file, searches for Atlassian notifications, and prints message headers and body text. This matters because it contains embedded credential extraction logic and accesses external email accounts.

## Facts
- Wrote 1280 bytes to /tmp/hermes-fetch-body.py (resolved: /private/tmp/hermes-fetch-body.py)
- Script connects to imap.gmail.com:993 via IMAP4_SSL and logs in to a Gmail account
- Password is extracted from ~/.config/himalaya/config.toml using regex matching echo '...'
- Searches INBOX for messages from noreply@po.atlassian.net since 27-Aug-2026
- Fetches BODY.PEEK[] for each matching UID and prints subject, date, and up to 3000 chars of body
- Lint check passed with status ok

## Concepts
- IMAP email fetching
- Python imaplib
- credential extraction from config

## Files
- `/tmp/hermes-fetch-body.py`
- `/private/tmp/hermes-fetch-body.py`

_Importance: 5 · Confidence: 1_
