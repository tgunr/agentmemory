---
type: CommandRun
title: Read email via himalaya CLI
description: Executing terminal command to fetch message details
resource: agentmemory://observation/obs_mxot9o63_2f9ece8cba18
tags: ["CLI email client", "email headers", "himalaya", "SMTP", "commandrun"]
timestamp: 2026-12-15T14:42:55.515231+00:00
source: agentmemory
session_id: local-4809ca9e5d3e2a7df49e6050e07d7f5c03882a417068cba356a3d2997e646e13
importance: 3
confidence: 1
---
# Summary

The agent used the himalaya CLI tool to read a specific email message in JSON format. This provides metadata such as sender info, recipient, and iCloud-specific headers for further processing.

## Facts
- Command executed: /opt/homebrew/bin/himalaya message read --account default 368923 --json
- The message was received from amazonses.com via iCloud MTA
- Recipient is davec@mac.com
- Email headers include X-Apple-MoveToFolder (INBOX) and X-ICL-Score

## Concepts
- CLI email client
- email headers
- himalaya
- SMTP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
