---
type: FileRead
title: Read email message file
description: Inspecting .emlx file content from macOS Mail Inbox
resource: agentmemory://observation/obs_mxobfu3k_5ca62f6e5a3e
tags: ["emlx", "email headers", "DKIM", "DMARC", "SMTP", "fileread"]
timestamp: 2026-12-15T06:23:50.048965+00:00
source: agentmemory
session_id: local-5615c9313c94093657fed4f8219abe2fe6bd3af1ca3de2f1c4b560f69810e22c
importance: 2
confidence: 1
---
# Summary

The tool read the raw content of an .emlx email file. This provides header information including sender, recipient, authentication results (SPF, DKIM, DMARC), and routing history.

## Facts
- File path: /Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/5/2/Messages/252900.emlx
- The email is a bounce notification from bounce-306274962c77-a3388f4c4c=10@tec35.com
- DMARC and DKIM authentication passed for mail.targetdailynews.com and tec35.com
- The message was received on Tue, 15 Dec 2026

## Concepts
- emlx
- email headers
- DKIM
- DMARC
- SMTP

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/5/2/Messages/252900.emlx`

_Importance: 2 · Confidence: 1_
