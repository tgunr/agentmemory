---
type: CommandRun
title: IMAP Email Header Inspection
description: Python script execution via terminal to fetch Gmail metadata
resource: agentmemory://observation/obs_mxoxujkb_d821d098adfd
tags: ["IMAP", "Gmail API", "Email header parsing", "Python imaplib", "commandrun"]
timestamp: 2026-12-15T16:51:07.787779+00:00
source: agentmemory
session_id: local-ae716b70fc8def6bb0c0ef3f2def268a365d9d198423f2641cdf13c3ea6c519f
importance: 4
confidence: 1
---
# Summary

The agent executed a Python script to inspect specific email headers via IMAP. This was done to retrieve metadata (subject, ID, date) for a predefined list of email UIDs to aid in task processing.

## Facts
- Connected to imap.gmail.com using credentials from ~/.hermes/.env
- Targeted specific UIDs: 174526, 174524, 174523, 174521, 174520, 174518
- Selected "[Gmail]/All Mail" mailbox in readonly mode
- Fetched headers including SUBJECT, MESSAGE-ID, DATE, and X-GM-LABELS

## Concepts
- IMAP
- Gmail API
- Email header parsing
- Python imaplib

## Files
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_
