---
type: CommandRun
title: Himalaya CLI reads three emails by message ID
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_mxxjx9jk_0c8907dcb7dc
tags: ["himalaya email CLI", "terminal command execution", "email message retrieval", "commandrun"]
timestamp: 2026-12-21T17:31:15.728386+00:00
source: agentmemory
session_id: local-5894e3911f619e69a2644487bbebb2a90d96d4af1bd803807a794f431f212449
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to search the default account Inbox for messages matching "subject X" and read three specific message IDs (369847, 369837, 369841). The output shows headers for emails from Cron Daemon, USAA, and D-Wave, all retrieved successfully with exit code 0. This demonstrates programmatic email retrieval using a terminal-based MUA.

## Facts
- Command used himalaya binary at /opt/homebrew/bin/himalaya to search and read emails
- Searched Inbox with subject filter "subject X" then read message IDs 369847, 369837, 369841
- Email 369847: Cron Daemon <davec@carltontc.com> to root@pve.polymicro.net, subject "Cron <root@pve> test -x /usr/sbin/anacron || { cd / && run-parts --report /etc/cron.daily; }"
- Email 369837: USAA <USAA.customer.service@mailcenter.usaa.com> to davec@mac.com, subject "Deposit to Your Bank Account"
- Email 369841: D-Wave <no-reply@q4inc.com> to davec@mac.com, subject "D-Wave - D-Wave Quantum Announces Participation in Upcoming Investor and User Conferences"
- Command completed successfully with exit code 0 and duration 4800ms

## Concepts
- himalaya email CLI
- terminal command execution
- email message retrieval

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
