---
type: file_write
title: Create email probe script
description: Writing a Python script to test IMAP connectivity and mail parsing
resource: agentmemory://observation/obs_mta1tb0h_4f0d5a7ee8bc
tags: ["IMAP protocol", "email parsing", "Python imaplib", "timezone handling", "file_write"]
timestamp: 2026-08-26T12:06:46.526507+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260826_070051
importance: 4
confidence: 1
---
# Summary

A diagnostic script was created to probe Gmail via IMAP. It aims to list folders and identify new messages since a specific timestamp to verify email retrieval capabilities.

## Facts
- Script uses imaplib and email modules to connect to imap.gmail.com
- Implements folder listing and UID searching since 2026-08-17
- Includes date comparison logic against a hardcoded PREV timestamp
- Uses BODY.PEEK[HEADER] to avoid marking emails as read during probing

## Concepts
- IMAP protocol
- email parsing
- Python imaplib
- timezone handling

## Files
- `/tmp/hermes-mail-probe.py`

_Importance: 4 · Confidence: 1_
