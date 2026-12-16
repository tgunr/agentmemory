---
type: CommandRun
title: Read email message via Himalaya CLI
description: Executing terminal command to retrieve message JSON
resource: agentmemory://observation/obs_mxop4xjc_8bdceb7e7ea2
tags: ["CLI email client", "Email headers", "SMTP routing", "himalaya", "commandrun"]
timestamp: 2026-12-15T12:47:15.912285+00:00
source: agentmemory
session_id: local-e46bedce477bbf6a37593543ed851b2850ace0d94fd6e12858f5564ae44213d5
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command using the Himalaya CLI to fetch a specific email message in JSON format. The output contains detailed email headers, including routing information through Amazon SES and Apple's mail infrastructure.

## Facts
- Command used: /opt/homebrew/bin/himalaya message read --account default 368923 --json
- Recipient: davec@mac.com
- Email received via Amazon SES and iCloud MTA
- Headers include X-Apple-MoveToFolder (INBOX) and X-ICL-Score

## Concepts
- CLI email client
- Email headers
- SMTP routing
- himalaya

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
