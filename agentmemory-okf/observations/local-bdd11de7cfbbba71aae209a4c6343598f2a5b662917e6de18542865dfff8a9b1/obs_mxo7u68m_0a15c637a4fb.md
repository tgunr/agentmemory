---
type: FileRead
title: Read email message file
description: Inspecting an .emlx file from the Mail inbox
resource: agentmemory://observation/obs_mxo7u68m_0a15c637a4fb
tags: ["emlx file format", "email headers", "DKIM signature", "DMARC", "mbox storage", "fileread"]
timestamp: 2026-12-15T04:43:00.502866+00:00
source: agentmemory
session_id: local-bdd11de7cfbbba71aae209a4c6343598f2a5b662917e6de18542865dfff8a9b1
importance: 2
confidence: 1
---
# Summary

The user read the raw content of an .emlx email file located within a macOS Mail mbox directory. The file contains headers including SMTP routing, authentication results (SPF/DKIM/DMARC), and Apple-specific metadata.

## Facts
- File path: /Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/5/2/Messages/252900.emlx
- Message source: bounce-306274962c77-a3388f4c4c=10@tec35.com
- Authentication: DMARC pass for mail.targetdailynews.com, DKIM pass for tec35.com
- X-Apple-Action: MOVE_TO_FOLDER/INBOX

## Concepts
- emlx file format
- email headers
- DKIM signature
- DMARC
- mbox storage

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/5/2/Messages/252900.emlx`

_Importance: 2 · Confidence: 1_
