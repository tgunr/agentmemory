---
type: CommandRun
title: List Gmail envelopes via Himalaya CLI
description: Ran himalaya envelope list --account gmail --page-size 25
resource: agentmemory://observation/obs_mxvqihh4_4843affdded6
tags: ["Himalaya email CLI", "Gmail IMAP envelope listing", "email thread", "commandrun"]
timestamp: 2026-12-20T11:00:11.127260+00:00
source: agentmemory
session_id: local-775f53d10e81d350397dd8eca902d6a5e612045a11e7d5d8235578b1faca3020
importance: 3
confidence: 1
---
# Summary

The agent listed Gmail email envelopes using the Himalaya CLI mail client. The output shows an active "Re: Hermes Agent" email thread from davec@mac.com alongside newsletters and notifications, indicating recent email activity across multiple sources.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25
- Output truncated by tail -40 showing 25 email headers from Gmail account
- Multiple emails in "Re: Hermes Agent" thread from davec@mac.com dated 2026-12-19 to 2026-12-20
- Other senders include Harvey Tools, Quora Digest, Ollama, Apple, Ground News
- Email IDs range from 114772 to 114792 with sizes from ~8 KiB to ~107 KiB

## Concepts
- Himalaya email CLI
- Gmail IMAP envelope listing
- email thread

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
