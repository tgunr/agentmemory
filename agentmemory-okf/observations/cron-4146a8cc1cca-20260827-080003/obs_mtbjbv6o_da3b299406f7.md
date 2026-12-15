---
type: file_edit
title: Fix IMAP connection class in mail-triage-check.py
description: Correcting incorrect SSL class usage for IMAP
resource: agentmemory://observation/obs_mtbjbv6o_da3b299406f7
tags: ["imaplib", "IMAP4_SSL", "Python imap connection", "file_edit"]
timestamp: 2026-08-27T13:04:52.124572+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_080003
importance: 5
confidence: 1
---
# Summary

The script was incorrectly attempting to use imaplib.SSL instead of the correct imaplib.IMAP4_SSL class for establishing a secure connection. This patch corrects the class name to enable proper IMAP authentication with Gmail.

## Facts
- Changed imaplib.SSL to imaplib.IMAP4_SSL
- Target host is imap.gmail.com on port 993
- The fix addresses a likely AttributeError or connection failure caused by using the wrong class

## Concepts
- imaplib
- IMAP4_SSL
- Python imap connection

## Files
- `/tmp/mail-triage-check.py`

_Importance: 5 · Confidence: 1_
