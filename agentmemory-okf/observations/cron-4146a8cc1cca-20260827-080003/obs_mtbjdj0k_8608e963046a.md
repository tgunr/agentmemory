---
type: file_write
title: Created mail-triage-check.py script
description: Python script for IMAP email triage and state management
resource: agentmemory://observation/obs_mtbjdj0k_8608e963046a
tags: ["IMAP email triage", "state management", "Python imaplib", "credential extraction", "file_write"]
timestamp: 2026-08-27T13:06:09.665551+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_080003
importance: 5
confidence: 1
---
# Summary

A Python automation script was created to triage emails by connecting to Gmail via IMAP. It reads configuration from a Himalaya config file and tracks progress using a local JSON state file to avoid re-processing old emails.

## Facts
- Script uses imaplib to connect to imap.gmail.com via SSL
- Retrieves credentials from ~/.config/himalaya/config.toml
- Maintains execution state in ~/.hermes/mail-triage-state.json
- Fetches emails since a baseline timestamp (default 24h) using SINCE command
- Parses message headers, flags, and text snippets (up to 1500 chars)

## Concepts
- IMAP email triage
- state management
- Python imaplib
- credential extraction

## Files
- `/private/tmp/mail-triage-check.py`

_Importance: 5 · Confidence: 1_
