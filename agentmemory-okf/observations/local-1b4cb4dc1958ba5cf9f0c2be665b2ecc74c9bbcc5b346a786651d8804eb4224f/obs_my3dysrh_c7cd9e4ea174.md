---
type: CommandRun
title: Read email message 370222 via himalaya CLI
description: Terminal command read a Chase payment alert email
resource: agentmemory://observation/obs_my3dysrh_c7cd9e4ea174
tags: ["himalaya", "CLI email client", "terminal command", "commandrun"]
timestamp: 2026-12-25T19:31:06.653984+00:00
source: agentmemory
session_id: local-1b4cb4dc1958ba5cf9f0c2be665b2ecc74c9bbcc5b346a786651d8804eb4224f
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI email client to read message 370222 from the default account. The message was a Chase alert about a scheduled Amazon Visa automatic payment dated December 25, 2026. The command completed successfully with exit code 0.

## Facts
- Tool: terminal, command: cd /tmp && /opt/homebrew/bin/himalaya message read --account default 370222 2>&1 | head -30
- Status: ok, exit_code: 0, duration_ms: 1408
- Email from: Chase <no.reply.alerts@chase.com>, to: davec@mac.com
- Subject: Your Amazon Visa automatic payment is scheduled
- Date: Fri, 25 Dec 2026 13:13:52 +0000

## Concepts
- himalaya
- CLI email client
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
