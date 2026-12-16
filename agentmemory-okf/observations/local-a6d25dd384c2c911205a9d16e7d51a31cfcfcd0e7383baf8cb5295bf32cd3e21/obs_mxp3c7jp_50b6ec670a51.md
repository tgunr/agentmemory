---
type: CommandRun
title: IMAP Search for Password Reset Email
description: Executing Python script to inspect Gmail via IMAP
resource: agentmemory://observation/obs_mxp3c7jp_50b6ec670a51
tags: ["IMAP", "Gmail API", "Python imaplib", "Email retrieval", "commandrun"]
timestamp: 2026-12-15T19:24:50.101526+00:00
source: agentmemory
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
importance: 5
confidence: 1
---
# Summary

The agent ran a Python script using imaplib to locate a specific password reset email. The search revealed that several emails matching the criteria were located in the Trash folder rather than the Inbox.

## Facts
- The script successfully connected to imap.gmail.com using credentials from ~/.hermes/.env
- Searched for emails with subject "Reset your Carlton TC password" or from "Carlton"
- Found matching UIDs [105511, 105512, 105513, 105998, 106064] in the "[Gmail]/Trash" folder
- No matching emails found in INBOX or Spam

## Concepts
- IMAP
- Gmail API
- Python imaplib
- Email retrieval

## Files
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
