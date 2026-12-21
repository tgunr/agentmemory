---
type: CommandRun
title: Himalaya email list filtered for specific senders
description: Terminal command querying default email account envelopes
resource: agentmemory://observation/obs_mxwmp2ew_e1d0cc729dac
tags: ["himalaya", "email CLI", "command-line email management", "commandrun"]
timestamp: 2026-12-21T02:01:05.912425+00:00
source: agentmemory
session_id: local-3af9fb6bd012f203d43707158429e5be0bdacc05a12c46fe3084557657d4cd3a
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list email envelopes from the default account, filtered by grep for specific senders and subjects. Five messages from December 20, 2026 matched, covering FedEx shipping, a PwnCNC inquiry, a USAA insurance bill, a GoDaddy renewal, and a VA appointment notice.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60 piped through grep -E
- Grep patterns: USAA, PwnCNC, FedEx, VA appointment, GoDaddy, 369820, 369812, 369815, 369793
- Exit code 0, no errors, status ok
- 5 matching emails returned, all dated 2026-12-20
- Senders include FedEx Delivery Manager, PwnCNC, USAA, GoDaddy Renewals, U.S. Department of Veterans Affairs
- Task ID: cron:4146a8cc1cca:d9df6dd7dcb64e35acd7497356721119

## Concepts
- himalaya
- email CLI
- command-line email management

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
