---
type: FileRead
title: Read email message file
description: Accessing .emlx file from Apple Mail mbox storage
resource: agentmemory://observation/obs_mxobfu3q_c87814f2e8a8
tags: ["emlx", "email headers", "DMARC", "DKIM", "SPF", "BIMI", "fileread"]
timestamp: 2026-12-15T06:23:50.054507+00:00
source: agentmemory
session_id: local-5615c9313c94093657fed4f8219abe2fe6bd3af1ca3de2f1c4b560f69810e22c
importance: 2
confidence: 1
---
# Summary

The agent read an .emlx email file from the user's local Apple Mail inbox. The email is a Craigslist search alert with verified sender authentication headers.

## Facts
- File path: /Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/5/2/Messages/252902.emlx
- Sender: "CL Search Alerts" <alerts@alerts.craigslist.org>
- Recipient: davec@mac.com
- Authentication: SPF pass, DKIM pass, DMARC pass (policy=reject)
- BIMI: Verified for craigslist.org

## Concepts
- emlx
- email headers
- DMARC
- DKIM
- SPF
- BIMI

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/5/2/Messages/252902.emlx`

_Importance: 2 · Confidence: 1_
