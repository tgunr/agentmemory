---
type: CommandRun
title: Inspect Hermes environment variables
description: Reading specific lines from ~/.hermes/.env
resource: agentmemory://observation/obs_mxortha7_69251e9992f7
tags: ["environment variables", "SMTP configuration", "IMAP configuration", ".env file", "commandrun"]
timestamp: 2026-12-15T14:02:20.479920+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 3
confidence: 1
---
# Summary

The user executed a sed command to extract and redact sensitive lines from the Hermes environment configuration. This reveals the email service settings and the browser path used by the agent.

## Facts
- EMAIL_ADDRESS is set to davec@mac.com
- EMAIL_IMAP_HOST and EMAIL_SMTP_HOST are configured for mail.me.com
- EMAIL_ALLOWED_USERS includes multiple personal and polymicro.net addresses
- GATEWAY_ALLOW_ALL_USERS is set to true
- AGENT_BROWSER_EXECUTABLE_PATH points to Google Chrome on macOS

## Concepts
- environment variables
- SMTP configuration
- IMAP configuration
- .env file

## Files
- `~/.hermes/.env`

_Importance: 3 · Confidence: 1_
