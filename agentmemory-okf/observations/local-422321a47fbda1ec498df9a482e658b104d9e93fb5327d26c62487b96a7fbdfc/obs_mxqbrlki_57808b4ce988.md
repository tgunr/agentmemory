---
type: CommandRun
title: List Sent Emails via Himalaya
description: Executing terminal command to view sent envelopes
resource: agentmemory://observation/obs_mxqbrlki_57808b4ce988
tags: ["CLI email client", "himalaya", "email envelopes", "commandrun"]
timestamp: 2026-12-16T16:08:31.218622+00:00
source: agentmemory
session_id: local-422321a47fbda1ec498df9a482e658b104d9e93fb5327d26c62487b96a7fbdfc
importance: 3
confidence: 1
---
# Summary

The user executed a command to list the most recent sent emails using the Himalaya CLI. This provides visibility into the sent message history and envelope IDs for further inspection or management.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope list --account default -m Sent -s 8
- Retrieved 8 sent messages from the 'default' account
- Messages include subjects like 'Bank Account', 'Unsubscribe', and 'DMARC TEST'
- Sender address is davec@mac.com

## Concepts
- CLI email client
- himalaya
- email envelopes

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
