---
type: CommandRun
title: List email messages in mbox directory
description: Listing .emlx files in a specific Mail Inbox subdirectory
resource: agentmemory://observation/obs_mxo9jbct_43f35947aeee
tags: ["Apple Mail", ".emlx files", "mbox format", "commandrun"]
timestamp: 2026-12-15T05:30:33.149584+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 3
confidence: 1
---
# Summary

The user ran a terminal command to inspect the contents of a macOS Mail directory. This revealed a list of .emlx message files, confirming the presence of email data in the targeted mbox subdirectory.

## Facts
- Directory path: /Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/3/6/Messages
- File format: .emlx (Apple Mail message format)
- Command executed: ls | head -n 30
- Identified files include standard .emlx and .partial.emlx files

## Concepts
- Apple Mail
- .emlx files
- mbox format

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/3/6/Messages`

_Importance: 3 · Confidence: 1_
