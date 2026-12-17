---
type: file_write
title: Create headless IMAP inbox probe
description: Implemented hermes-mail-probe.py for email triage
resource: agentmemory://observation/obs_mtbh2lmp_4fab56c36bf5
tags: ["IMAP protocol", "Email header parsing", "Headless probe", "JSON output", "cron job automation", "file_write"]
timestamp: 2026-08-27T12:01:40.601532+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_070026
importance: 6
confidence: 1
---
# Summary

A new Python script was created to act as a headless probe for an email triage cron job. It extracts IMAP credentials from an existing configuration file and fetches new emails via IMAP, providing structured JSON output for subsequent processing.

## Facts
- The script reads credentials from ~/.config/himalaya/config.toml using regex
- Queries INBOX and "All Mail" for messages newer than LAST_RUN_UTC
- Uses imaplib and email modules to parse headers (From, Subject, To, Message-ID)
- Outputs parsed email candidates as JSON for downstream classification
- Handles Gmail-specific folder structures and RFC822 header decoding

## Concepts
- IMAP protocol
- Email header parsing
- Headless probe
- JSON output
- cron job automation

## Files
- `/private/tmp/hermes-mail-probe.py`

_Importance: 6 · Confidence: 1_
