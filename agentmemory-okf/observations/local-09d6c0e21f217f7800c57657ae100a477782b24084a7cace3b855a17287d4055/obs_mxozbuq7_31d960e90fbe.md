---
type: CommandRun
title: Read email message via Himalaya CLI
description: Executing terminal command to fetch message details in JSON
resource: agentmemory://observation/obs_mxozbuq7_31d960e90fbe
tags: ["CLI email client", "SMTP headers", "JSON parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T17:32:35.023478+00:00
source: agentmemory
session_id: local-09d6c0e21f217f7800c57657ae100a477782b24084a7cace3b855a17287d4055
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command using the Himalaya CLI to retrieve a specific email message in JSON format. This allows for programmatic inspection of email headers, routing, and content for the account 'default'.

## Facts
- Command used: /opt/homebrew/bin/himalaya message read --account default 368923 --json
- Message recipient: davec@mac.com
- Email metadata includes Amazon SES return path and iCloud MTA routing information
- The output contains detailed SMTP headers including received paths, X-Apple-MoveToFolder, and X-ICL-Score

## Concepts
- CLI email client
- SMTP headers
- JSON parsing
- himalaya CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
