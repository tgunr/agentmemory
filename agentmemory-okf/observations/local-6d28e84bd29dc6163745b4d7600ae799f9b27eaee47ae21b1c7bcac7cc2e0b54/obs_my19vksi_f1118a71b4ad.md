---
type: CommandRun
title: Read 7 emails via himalaya CLI (security notice and project updates)
description: Terminal command using himalaya message read for message IDs 370013, 370079, 370073, 370085, 370089, 370099, 370100
resource: agentmemory://observation/obs_my19vksi_f1118a71b4ad
tags: ["himalaya CLI email client", "message read command", "security breach notification", "email inbox triage", "commandrun"]
timestamp: 2026-12-24T08:01:05.538200+00:00
source: agentmemory
session_id: local-6d28e84bd29dc6163745b4d7600ae799f9b27eaee47ae21b1c7bcac7cc2e0b54
importance: 2
confidence: 1
---
# Summary

A terminal command batch used the himalaya CLI to fetch the first 45 lines of seven email messages from the default account. The output reveals a Smithery data-breach security notice plus unrelated marketing and personal emails. This provides context on recent inbox activity and a security incident affecting the account holder.

## Facts
- Command used H=/opt/homebrew/bin/himalaya and looped over message IDs 370013 370079 370073 370085 370089 370099 370100 with message read --account default, piping each through head -45.
- Message 370013 is a Smithery Security Team notice dated Wed, 23 Dec 2026 01:48:00 +0000 to davec@mac.com, subject "Security notice: your Smithery account details".
- Smithery notice states unauthorized access occurred approximately 12:30 am to 12:30 pm Pacific on December 16, exposing a database login holding email addresses, account names, Smithery API keys, and connected service names; no evidence of exfiltration but not ruled out.
- Smithery blocked discovered unauthorized access as of December 16 8:15pm Pacific and directs questions to security@smithery.ai.
- Message 370079 is from support@filefinity.com dated Wed, 23 Dec 2026 17:03:03 +0000, subject "Onefinity CNC just published a new project", HTML email (5.14 KiB).
- Message 370073 is from Tom Bills <tom@theartoflutherie.com> dated Wed, 23 Dec 2026 15:21:18 +0000, subject "Two brothers and a guitar", text/plain 6.59 KiB.

## Concepts
- himalaya CLI email client
- message read command
- security breach notification
- email inbox triage

_Importance: 2 · Confidence: 1_
