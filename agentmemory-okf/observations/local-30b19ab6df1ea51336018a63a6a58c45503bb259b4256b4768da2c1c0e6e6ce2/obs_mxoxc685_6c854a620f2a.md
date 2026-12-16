---
type: CommandRun
title: Read email message via Himalaya
description: Executing terminal command to fetch email content in JSON format
resource: agentmemory://observation/obs_mxoxc685_6c854a620f2a
tags: ["CLI email client", "SMTP headers", "JSON parsing", "himalaya", "commandrun"]
timestamp: 2026-12-15T16:36:50.693600+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 3
confidence: 1
---
# Summary

The user executed a command using the Himalaya CLI to read a specific email message in JSON format. The output contains detailed SMTP headers, routing information, and metadata for the message.

## Facts
- Command used: /opt/homebrew/bin/himalaya message read --account default 368924 --json
- Recipient: davec@mac.com
- Sender infrastructure: Amazon SES (54.240.9.19) via iCloud MTA
- Email headers include X-ICL-RepId and X-ICL-Score (2.333033234220)

## Concepts
- CLI email client
- SMTP headers
- JSON parsing
- himalaya

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
