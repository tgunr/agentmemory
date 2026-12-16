---
type: CommandRun
title: Read email message via Himalaya
description: Using terminal to fetch email details in JSON format
resource: agentmemory://observation/obs_mxozbs4e_72f5a4bdeb90
tags: ["CLI email client", "Himalaya", "email headers", "SMTP routing", "commandrun"]
timestamp: 2026-12-15T17:32:31.646247+00:00
source: agentmemory
session_id: local-09d6c0e21f217f7800c57657ae100a477782b24084a7cace3b855a17287d4055
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command using the Himalaya CLI to read a specific email message. The output contains detailed JSON metadata including headers, routing information, and Apple-specific mail handling properties.

## Facts
- Command executed: /opt/homebrew/bin/himalaya message read --account default 368925 --json
- Email recipient: davec@mac.com
- Email headers include X-Apple-MoveToFolder: INBOX and X-ICL-Score: 2.333033224220
- Sender infrastructure: SendGrid (xvfrqtws.outbound-mail.sendgrid.net) via iCloud MTA

## Concepts
- CLI email client
- Himalaya
- email headers
- SMTP routing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
