---
type: CommandRun
title: Read email message via Himalaya CLI
description: Querying message ID 368925 in default account
resource: agentmemory://observation/obs_mxop4vue_203df8a35ea5
tags: ["CLI email client", "JSON email parsing", "SMTP headers", "himalaya", "commandrun"]
timestamp: 2026-12-15T12:47:13.718505+00:00
source: agentmemory
session_id: local-e46bedce477bbf6a37593543ed851b2850ace0d94fd6e12858f5564ae44213d5
importance: 3
confidence: 1
---
# Summary

The terminal was used to execute a Himalaya CLI command to retrieve a specific email message in JSON format. This allows for programmatic inspection of email headers and body content.

## Facts
- Command used: /opt/homebrew/bin/himalaya message read --account default 368925 --json
- Email received from SendGrid (xvfrqtws.outbound-mail.sendgrid.net) via iCloud SMTP
- Recipient: davec@mac.com
- Message contains complex JSON metadata including X-ICL-Info and X-ICL-Score headers

## Concepts
- CLI email client
- JSON email parsing
- SMTP headers
- himalaya

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
