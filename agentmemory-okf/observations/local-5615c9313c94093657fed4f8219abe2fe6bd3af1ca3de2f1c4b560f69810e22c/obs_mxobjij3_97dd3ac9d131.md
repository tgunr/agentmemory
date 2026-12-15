---
type: Search
title: Search email headers in .emlx file
description: Searching for From, Subject, and Date patterns in a Junk mail message
resource: agentmemory://observation/obs_mxobjij3_97dd3ac9d131
tags: ["email headers", ".emlx files", "mbox format", "regex pattern matching", "search"]
timestamp: 2026-12-15T06:26:41.679217+00:00
source: agentmemory
session_id: local-5615c9313c94093657fed4f8219abe2fe6bd3af1ca3de2f1c4b560f69810e22c
importance: 3
confidence: 1
---
# Summary

The agent searched an .emlx file within a Junk.mbox directory to extract email header information. It successfully identified the sender, subject line, and timestamp of the message.

## Facts
- File searched: /Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Junk.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/5/2/Messages/252879.emlx
- Matches found: From: "The Post Millennial" <news@daily.thepostmillennial.com>, Subject: BREAKING EXCLUSIVE: Portland Antifa defendant dead..., Date: Mon, 14 Dec 2026 19:00:32 +0000
- Pattern used: ^(From|Subject|Date):

## Concepts
- email headers
- .emlx files
- mbox format
- regex pattern matching

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Junk.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/5/2/Messages/252879.emlx`

_Importance: 3 · Confidence: 1_
