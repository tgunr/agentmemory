---
type: CommandRun
title: Read email message via Himalaya CLI
description: Executing terminal command to retrieve email metadata
resource: agentmemory://observation/obs_mxot9ma4_ddbcd65611de
tags: ["CLI email client", "SMTP headers", "JSON output parsing", "himalaya", "commandrun"]
timestamp: 2026-12-15T14:42:53.068942+00:00
source: agentmemory
session_id: local-4809ca9e5d3e2a7df49e6050e07d7f5c03882a417068cba356a3d2997e646e13
importance: 3
confidence: 1
---
# Summary

The agent executed a terminal command using the Himalaya CLI to read a specific email message in JSON format. The output contains detailed SMTP headers and routing information for an email sent to davec@mac.com.

## Facts
- Command used: /opt/homebrew/bin/himalaya message read --account default 368924 --json
- Recipient: davec@mac.com
- Email headers include X-Apple-MoveToFolder (INBOX) and X-ICL-RepId
- Message routed via Amazon SES and iCloud MTA

## Concepts
- CLI email client
- SMTP headers
- JSON output parsing
- himalaya

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
