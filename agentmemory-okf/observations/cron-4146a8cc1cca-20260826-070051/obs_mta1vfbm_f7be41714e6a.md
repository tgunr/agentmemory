---
type: CommandRun
title: IMAP Email Search and Filter
description: Python script to scan Gmail inbox for recent messages
resource: agentmemory://observation/obs_mta1vfbm_f7be41714e6a
tags: ["IMAP", "Python email parsing", "email.utils.parsedate_to_datetime", "commandrun"]
timestamp: 2026-08-26T12:08:25.423990+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260826_070051
importance: 2
confidence: 1
---
# Summary

A Python script was executed via terminal to inspect recent emails in the user's Gmail account. It lists subjects and senders but failed to correctly extract or normalize the internal date for all messages, resulting in '?' values.

## Facts
- Searched "[Gmail]/All Mail" via IMAP for messages since 2026-08-17
- Total messages found since Aug 17: 16
- Messages identified from Stripe, Netdata Cloud, and various personal contacts
- Internal date parsing returned '?' for all messages, suggesting an issue with reading INTERNALDATE or timestamp interpretation

## Concepts
- IMAP
- Python email parsing
- email.utils.parsedate_to_datetime

## Files
- `/tmp`

_Importance: 2 · Confidence: 1_
