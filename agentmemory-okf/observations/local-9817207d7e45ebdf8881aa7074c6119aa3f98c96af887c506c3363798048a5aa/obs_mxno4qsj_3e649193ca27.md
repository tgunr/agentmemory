---
type: CommandRun
title: List Gmail Inbox Envelopes
description: Using himalaya CLI to fetch email metadata
resource: agentmemory://observation/obs_mxno4qsj_3e649193ca27
tags: ["CLI email client", "himalaya", "IMAP/Gmail API", "email envelope", "commandrun"]
timestamp: 2026-12-14T19:31:21.379541+00:00
source: agentmemory
session_id: local-9817207d7e45ebdf8881aa7074c6119aa3f98c96af887c506c3363798048a5aa
importance: 2
confidence: 1
---
# Summary

The agent executed a terminal command using the himalaya CLI to list the most recent 100 emails in the Gmail INBOX. This provides a summary of recent communications and subjects to help identify relevant information.

## Facts
- Command executed: himalaya envelope list --account gmail --mailbox INBOX --json --page-size 100
- Retrieved multiple email envelopes including threads about "Hermes Agent" and "Security alert" from Google
- Emails involve senders such as davec@mac.com and no-reply@accounts.google.com

## Concepts
- CLI email client
- himalaya
- IMAP/Gmail API
- email envelope

## Files
- `none`

_Importance: 2 · Confidence: 1_
