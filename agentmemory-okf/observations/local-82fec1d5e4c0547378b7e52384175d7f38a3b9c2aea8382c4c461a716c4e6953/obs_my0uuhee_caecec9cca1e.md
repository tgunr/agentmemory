---
type: CommandRun
title: Attempted to read four email messages with invalid --pre flag
description: Cron task tried Himalaya message reads for IDs 370083, 370081, 370100, and 370099
resource: agentmemory://observation/obs_my0uuhee_caecec9cca1e
tags: ["Himalaya CLI", "email message read", "command-line syntax", "commandrun"]
timestamp: 2026-12-24T01:00:20.246662+00:00
source: agentmemory
session_id: local-82fec1d5e4c0547378b7e52384175d7f38a3b9c2aea8382c4c461a716c4e6953
importance: 3
confidence: 1
---
# Summary

The cron task attempted to read four message IDs, but every invocation failed because --pre is not a supported option. The tool output confirms the CLI syntax requires the message ID as a positional argument after --account.

## Facts
- Command used /opt/homebrew/bin/himalaya message read --account default --pre <id>.
- Himalaya rejected --pre as an unexpected argument for all four IDs.
- Correct usage is himalaya message read --account <NAME> <ID>.
- No email content was retrieved.

## Concepts
- Himalaya CLI
- email message read
- command-line syntax

_Importance: 3 · Confidence: 1_
