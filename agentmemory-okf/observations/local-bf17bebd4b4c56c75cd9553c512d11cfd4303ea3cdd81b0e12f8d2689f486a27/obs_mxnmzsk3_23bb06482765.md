---
type: FileRead
title: Read plex-support-watch.py
description: Inspecting IMAP email monitoring script
resource: agentmemory://observation/obs_mxnmzsk3_23bb06482765
tags: ["IMAP email monitoring", "Python imaplib", "UID tracking", "email parsing", "fileread"]
timestamp: 2026-12-14T18:59:30.771637+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 3
confidence: 1
---
# Summary

The user read the implementation of a Python script designed to monitor specific Plex-related support emails via IMAP. The script identifies new messages by comparing UIDs against a known set and prints details of fresh messages.

## Facts
- Script uses imaplib.IMAP4_SSL to connect to imap.gmail.com on port 993
- Targets '[Gmail]/All Mail' folder
- Filters for emails from 'plexapp.com' or 'plex.tv'
- Maintains state via seen_uids() and save_uids() to track processed messages
- Extracts sender, date, subject, and first 1500 characters of plain text

## Concepts
- IMAP email monitoring
- Python imaplib
- UID tracking
- email parsing

## Files
- `/Users/davec/.hermes/scripts/plex-support-watch.py`

_Importance: 3 · Confidence: 1_
