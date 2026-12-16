---
type: CommandRun
title: Search Gmail IMAP folders for specific Message-IDs
description: Python script execution via terminal
resource: agentmemory://observation/obs_mxoxwddj_d41e1fc1bbca
tags: ["IMAP", "Gmail API", "python imaplib", "message-id search", "commandrun"]
timestamp: 2026-12-15T16:52:33.079928+00:00
source: agentmemory
session_id: local-ae716b70fc8def6bb0c0ef3f2def268a365d9d198423f2641cdf13c3ea6c519f
importance: 3
confidence: 1
---
# Summary

A Python script was executed to locate specific emails across multiple Gmail IMAP folders. The search confirmed that the targeted messages reside in the 'Sent Mail' directory, while other folders like INBOX and Spam contained no matches.

## Facts
- Searched INBOX, [Gmail]/Spam, [Gmail]/Trash, and [Gmail]/Sent Mail
- Three specific Message-IDs were targeted
- All target messages were found in the [Gmail]/Sent Mail folder
- Authentication used GMAIL_APP_PW from ~/.hermes/.env

## Concepts
- IMAP
- Gmail API
- python imaplib
- message-id search

## Files
- `~/.hermes/.env`

_Importance: 3 · Confidence: 1_
