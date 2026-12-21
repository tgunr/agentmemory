---
type: file_write
title: Created headless IMAP inbox probe script
description: Python script for email-inbox-triage cron job credential handling and message fetching
resource: agentmemory://observation/obs_mtbh4c0k_982b989fc8c5
tags: ["IMAP email fetching", "Python imaplib", "email parsing", "Gmail All Mail folder", "credential loading from config file", "file_write"]
timestamp: 2026-08-27T12:03:01.167812+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_070026
importance: 5
confidence: 1
---
# Summary

A Python IMAP probe was written to /private/tmp/hermes-mail-probe.py. It dynamically loads credentials from the himalaya config, selects INBOX and All Mail on Gmail, fetches messages after the last run timestamp, and emits JSON candidates with headers and body snippets for an email triage pipeline. The write was verified and passed linting.

## Facts
- Wrote /private/tmp/hermes-mail-probe.py, 4635 bytes, directories created and verified
- Script reads IMAP credentials from ~/.config/himalaya/config.toml at runtime with no hardcoded secrets
- Connects to imap.gmail.com:993 via IMAP4_SSL and queries INBOX plus Gmail All Mail folder
- LAST_RUN_UTC is set to 2026-08-27T11:34:21Z for filtering messages newer than last run
- Outputs parsed message candidates (From, Subject, To, Date, body snippet) as JSON for downstream classification
- Lint status passed with no output

## Concepts
- IMAP email fetching
- Python imaplib
- email parsing
- Gmail All Mail folder
- credential loading from config file

## Files
- `/private/tmp/hermes-mail-probe.py`

_Importance: 5 · Confidence: 1_
