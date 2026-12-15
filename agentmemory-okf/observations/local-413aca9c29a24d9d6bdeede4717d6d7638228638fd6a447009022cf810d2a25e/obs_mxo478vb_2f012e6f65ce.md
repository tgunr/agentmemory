---
type: CommandRun
title: Read email message using himalaya
description: Retrieving message ID 368909 via terminal
resource: agentmemory://observation/obs_mxo478vb_2f012e6f65ce
tags: ["CLI email client", "himalaya", "email headers", "SMTP routing", "commandrun"]
timestamp: 2026-12-15T03:01:11.975707+00:00
source: agentmemory
session_id: local-413aca9c29a24d9d6bdeede4717d6d7638228638fd6a447009022cf810d2a25e
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to read a specific email from the INBOX using the himalaya CLI. The output provides detailed JSON metadata including headers, routing information, and recipient details.

## Facts
- Command used: himalaya message read --account default --mailbox INBOX --json 368909
- Message content includes bounce/return path: bounces+10020310-b681-davec=mac.com@em6404.mail.greentractortalk.com
- Original recipient: rfc822;davec@mac.com
- Received date: 2026-12-15 02:54:20
- The message contains Apple-specific headers like X-Apple-MoveToFolder: INBOX

## Concepts
- CLI email client
- himalaya
- email headers
- SMTP routing

## Files
- `/tmp/m368909.json`
- `/tmp/r2.txt`

_Importance: 3 · Confidence: 1_
