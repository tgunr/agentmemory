---
type: CommandRun
title: Read email message via Himalaya CLI
description: Executing himalaya message read command
resource: agentmemory://observation/obs_mxozbtgt_ad0dd718f112
tags: ["CLI email client", "JSON parsing", "email headers", "himalaya", "commandrun"]
timestamp: 2026-12-15T17:32:33.389660+00:00
source: agentmemory
session_id: local-09d6c0e21f217f7800c57657ae100a477782b24084a7cace3b855a17287d4055
importance: 3
confidence: 1
---
# Summary

The agent used the Himalaya CLI to retrieve a specific email message (ID 368924) in JSON format. This provides detailed header information, including routing, timestamps, and iCloud-specific metadata.

## Facts
- Command executed: /opt/homebrew/bin/himalaya message read --account default 368924 --json
- Recipient: davec@mac.com
- Message source: amazonses.com via iCloud MTA
- Output format: JSON containing full email headers and metadata

## Concepts
- CLI email client
- JSON parsing
- email headers
- himalaya

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
