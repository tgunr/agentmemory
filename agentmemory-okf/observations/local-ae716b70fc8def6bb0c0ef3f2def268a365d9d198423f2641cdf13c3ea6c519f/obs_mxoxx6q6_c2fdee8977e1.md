---
type: CommandRun
title: Search Gmail for emails to admin@carltontc.com
description: IMAP script execution via terminal
resource: agentmemory://observation/obs_mxoxx6q6_c2fdee8977e1
tags: ["IMAP", "Gmail API", "Python imaplib", "Email automation", "commandrun"]
timestamp: 2026-12-15T16:53:11.118511+00:00
source: agentmemory
session_id: local-ae716b70fc8def6bb0c0ef3f2def268a365d9d198423f2641cdf13c3ea6c519f
importance: 4
confidence: 1
---
# Summary

The agent executed a Python script via the terminal to inspect recent emails sent to the administrator account. This was done to audit or retrieve information from the Gmail inbox using IMAP.

## Facts
- Accessed Gmail via imaplib using credentials from ~/.hermes/.env
- Targeted recipient: admin@carltontc.com
- Found 7 emails matching the criteria in "[Gmail]/All Mail"
- Retrieved UIDs for the last 12 matching messages

## Concepts
- IMAP
- Gmail API
- Python imaplib
- Email automation

## Files
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_
