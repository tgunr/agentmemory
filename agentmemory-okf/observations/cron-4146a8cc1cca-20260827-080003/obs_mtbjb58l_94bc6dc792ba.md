---
type: file_write
title: Mail triage IMAP checker script written
description: Python script for Gmail IMAP metadata fetch since last run
resource: agentmemory://observation/obs_mtbjb58l_94bc6dc792ba
tags: ["IMAP email retrieval", "Python imaplib", "credential parsing from TOML config", "mail triage baseline tracking", "file_write"]
timestamp: 2026-08-27T13:04:18.498175+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_080003
importance: 5
confidence: 1
---
# Summary

A Python mail triage script was created that authenticates to Gmail IMAP using credentials parsed from a himalaya config file, compares against a persisted state baseline, and retrieves email metadata (flags, date, sender, subject, headers) for new messages since the last run. The script handles login failures and fetch errors gracefully by recording them in a JSON error list.

## Facts
- Script written to /private/tmp/mail-triage-check.py, 5129 bytes, verified with lint status ok
- Connects to imap.gmail.com:993 using imaplib.SSL with 30s timeout
- Extracts account email and password from ~/.config/himalaya/config.toml via regex (auth.cmd echo pattern)
- Loads baseline timestamp from ~/.hermes/mail-triage-state.json (last_run_utc or last_run), defaults to 24 hours ago
- Fetches FLAGS, INTERNALDATE, ENVELOPE, and BODY.PEEK[HEADER] for messages SINCE baseline in each folder
- Outputs JSON with account, baseline_utc, folders, and errors array

## Concepts
- IMAP email retrieval
- Python imaplib
- credential parsing from TOML config
- mail triage baseline tracking

## Files
- `/private/tmp/mail-triage-check.py`

_Importance: 5 · Confidence: 1_
