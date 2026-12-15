---
type: file_write
title: Create mail triage script
description: Writing hermes-mail-triage.py to /private/tmp/
resource: agentmemory://observation/obs_mtbg0qcf_cc066088ee74
tags: ["IMAP email triage", "Python imaplib", "watermark pattern", "email header parsing", "file_write"]
timestamp: 2026-08-27T11:32:13.743842+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_063018
importance: 6
confidence: 1
---
# Summary

A Python script was created to triage emails by fetching messages from IMAP since a specific watermark. It extracts metadata and headers into a structured format for further processing.

## Facts
- The script uses imaplib to connect to imap.gmail.com
- It retrieves credentials from ~/.config/himalaya/config.toml via a regex on auth.cmd
- It implements a watermark mechanism using a datetime boundary to avoid reprocessing old emails
- It parses email headers (From, To, Cc, Subject, Date) and fetches body snippets
- It iterates through INBOX and [Gmail]/All Mail folders

## Concepts
- IMAP email triage
- Python imaplib
- watermark pattern
- email header parsing

## Files
- `/private/tmp/hermes-mail-triage.py`

_Importance: 6 · Confidence: 1_
