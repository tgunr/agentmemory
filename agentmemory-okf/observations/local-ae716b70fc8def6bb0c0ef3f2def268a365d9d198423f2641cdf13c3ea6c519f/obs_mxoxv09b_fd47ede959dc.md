---
type: CommandRun
title: IMAP Email Metadata Search
description: Querying Gmail via imaplib for specific Message-IDs
resource: agentmemory://observation/obs_mxoxv09b_fd47ede959dc
tags: ["IMAP", "imaplib", "Gmail API", "Message-ID", "Python automation", "commandrun"]
timestamp: 2026-12-15T16:51:29.423170+00:00
source: agentmemory
session_id: local-ae716b70fc8def6bb0c0ef3f2def268a365d9d198423f2641cdf13c3ea6c519f
importance: 4
confidence: 1
---
# Summary

A python script was executed via terminal to connect to Gmail's IMAP server and verify the presence and metadata of specific emails. This was used to validate the existence and properties of messages related to 'PVE', 'Mini.local', and 'pro.local'.

## Facts
- Targeted 6 specific Message-IDs across different domains (pve.polymicro.net and carltontc.com).
- Retrieved UIDs, X-GM-MSGID, X-GM-LABELS, and INTERNALDATE for each message.
- All searched messages were successfully found with status 'OK'.
- Credentials were retrieved from ~/.hermes/.env via a python script.

## Concepts
- IMAP
- imaplib
- Gmail API
- Message-ID
- Python automation

## Files
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_
