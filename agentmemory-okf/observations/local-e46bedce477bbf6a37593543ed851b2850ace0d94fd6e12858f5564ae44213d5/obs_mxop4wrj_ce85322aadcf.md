---
type: CommandRun
title: Read email message via Himalaya CLI
description: Executing himalaya message read command
resource: agentmemory://observation/obs_mxop4wrj_ce85322aadcf
tags: ["CLI email client", "email headers", "himalaya", "SMTP", "commandrun"]
timestamp: 2026-12-15T12:47:14.911558+00:00
source: agentmemory
session_id: local-e46bedce477bbf6a37593543ed851b2850ace0d94fd6e12858f5564ae44213d5
importance: 3
confidence: 1
---
# Summary

The agent used the Himalaya CLI tool to retrieve the contents of a specific email message in JSON format. This provides access to email headers, body, and metadata for further processing or analysis.

## Facts
- Command used: /opt/homebrew/bin/himalaya message read --account default 368924 --json
- Recipient: davec@mac.com
- Message contains complex headers including X-Apple-UUID and X-ICL-Info
- Email routed through Amazon SES and iCloud MTA

## Concepts
- CLI email client
- email headers
- himalaya
- SMTP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
