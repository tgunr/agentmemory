---
type: CommandRun
title: himalaya message read fails with unsupported --preview flag
description: Loop over 4 email IDs using /opt/homebrew/bin/himalaya
resource: agentmemory://observation/obs_my3mialu_e1d6bf301865
tags: ["himalaya CLI", "email message read", "command line argument error", "commandrun"]
timestamp: 2026-12-25T23:30:13.170009+00:00
source: agentmemory
session_id: local-59c5a0ff9a1aa25543453bebf33395ad4aa98fb4043de55ed07f73a47f3e588c
importance: 4
confidence: 1
---
# Summary

A shell loop tried to preview four email messages using himalaya with an unsupported --preview flag. Every invocation failed with the same argument error, showing the flag does not exist for the message read subcommand. The correct invocation omits --preview and takes only the account name and message ID.

## Facts
- Command attempted to read messages 370261, 370254, 370255, 370253 via himalaya message read --account default --preview "$id"
- All 4 attempts returned: error: unexpected argument '--preview' found
- Correct usage per CLI help: himalaya message read --account <NAME> <ID>
- Shell exit code was 0 despite himalaya errors
- Task ID: cron:4146a8cc1cca:88b997fa40454939a08e1df085c7905a

## Concepts
- himalaya CLI
- email message read
- command line argument error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
