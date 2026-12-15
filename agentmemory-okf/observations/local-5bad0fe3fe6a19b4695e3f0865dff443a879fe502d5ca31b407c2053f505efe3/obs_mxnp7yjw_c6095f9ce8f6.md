---
type: CommandRun
title: Read Email Message via Himalaya
description: Executing terminal command to fetch email content in JSON format
resource: agentmemory://observation/obs_mxnp7yjw_c6095f9ce8f6
tags: ["CLI email client", "IMAP/Mail retrieval", "JSON parsing", "commandrun"]
timestamp: 2026-12-14T20:01:51.020585+00:00
source: agentmemory
session_id: local-5bad0fe3fe6a19b4695e3f0865dff443a879fe502d5ca31b407c2053f505efe3
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command using the Himalaya CLI to retrieve the details of a specific email (ID 368773) from the INBOX. The output contains extensive metadata including headers, routing information, and body parts in JSON format.

## Facts
- Command used: himalaya message read --account default --mailbox INBOX --json 368773
- Recipient: davec@mac.com
- The message was received from mailjet.com (o118.p9.mailjet.com)
- Headers include X-Apple-MoveToFolder: INBOX and X-ICL-Score: 2.333033234220

## Concepts
- CLI email client
- IMAP/Mail retrieval
- JSON parsing

## Files
- `none`

_Importance: 3 · Confidence: 1_
