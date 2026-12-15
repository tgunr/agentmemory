---
type: CommandRun
title: Read email message via himalaya
description: Using himalaya CLI to retrieve message 368908 in JSON format
resource: agentmemory://observation/obs_mxo4784u_f1e5ecb7f27c
tags: ["himalaya CLI", "email headers", "SMTP routing", "JSON parsing", "commandrun"]
timestamp: 2026-12-15T03:01:11.022239+00:00
source: agentmemory
session_id: local-413aca9c29a24d9d6bdeede4717d6d7638228638fd6a447009022cf810d2a25e
importance: 3
confidence: 1
---
# Summary

The agent executed a terminal command to read a specific email message from the INBOX using the himalaya CLI. The output includes detailed JSON metadata regarding headers, routing, and message parts, which is essential for processing the email content.

## Facts
- Command used: himalaya message read --account default --mailbox INBOX --json 368908
- Message headers include return-path: ss-34504702+davec=mac.com@alerts.craigslist.org
- Original recipient was rfc822;davec@mac.com
- The email was received via iCloud MTA (p00-icloudmta-smtpin-us-west-2a-60-percent-21)
- Message metadata shows X-Apple-MoveToFolder: INBOX

## Concepts
- himalaya CLI
- email headers
- SMTP routing
- JSON parsing

## Files
- `/tmp/m368908.json`
- `/tmp/r1.txt`

_Importance: 3 · Confidence: 1_
