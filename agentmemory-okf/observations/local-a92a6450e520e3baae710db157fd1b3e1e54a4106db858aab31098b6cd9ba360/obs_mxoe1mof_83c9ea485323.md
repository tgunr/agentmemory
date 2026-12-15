---
type: FileRead
title: List Apple Mail Library directory contents
description: Inspecting local mailboxes in the V10 Mail directory
resource: agentmemory://observation/obs_mxoe1mof_83c9ea485323
tags: ["Apple Mail storage", ".mbox format", "macOS Mail Library", "fileread"]
timestamp: 2026-12-15T07:36:46.095429+00:00
source: agentmemory
session_id: local-a92a6450e520e3baae710db157fd1b3e1e54a4106db858aab31098b6cd9ba360
importance: 2
confidence: 1
---
# Summary

The agent read the contents of the Apple Mail V10 storage directory to identify available mailboxes. This provides a map of the user's email structure and folder organization.

## Facts
- Directory path: /Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F
- Contains 46 entries, mostly .mbox directories
- Key mailboxes include INBOX.mbox, Sent Messages.mbox, Junk.mbox, and various custom mailboxes like Amazon.mbox, DIY.mbox, and Receipts.mbox
- A .mboxCache.plist file is present

## Concepts
- Apple Mail storage
- .mbox format
- macOS Mail Library

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F`

_Importance: 2 · Confidence: 1_
