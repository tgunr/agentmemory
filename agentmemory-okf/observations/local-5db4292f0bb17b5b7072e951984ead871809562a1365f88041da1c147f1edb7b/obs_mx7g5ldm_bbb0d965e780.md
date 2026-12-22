---
type: CommandRun
title: Inspected Apple Mail .emlx file headers and plist tail
description: Terminal command read head/tail of a macOS Mail message file
resource: agentmemory://observation/obs_mx7g5ldm_bbb0d965e780
tags: ["Apple Mail .emlx format", "email header inspection", "property list (plist)", "macOS Mail V10 storage", "commandrun"]
timestamp: 2026-12-03T11:03:45.274074+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to inspect the beginning and end of an Apple Mail .emlx message file. The output shows standard email headers from a Substack newsletter delivered through iCloud, plus an embedded Apple property list block containing message metadata such as color, conversation ID, and remote ID.

## Facts
- Command: head -c 600 and tail -c 400 on /Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/3/2/Messages/239948.emlx
- Exit code 0, no error; command succeeded
- Email is from Substack (bounce+fab2d1.072c7b-davec=mac.com@mg1.substack.com) to davec@mac.com via iCloud mail gateway
- Date header: Thu, 5 Nov 2026 14:44:14 GMT; X-Apple-UUID f38ae584-1b76-4f4c-9c51-b5cd4901efa7
- Tail contains Apple plist with color 84955b, conversation-id 144134, date-received 1793889854, flags 9663937665, remote-id 365087

## Concepts
- Apple Mail .emlx format
- email header inspection
- property list (plist)
- macOS Mail V10 storage

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/3/2/Messages/239948.emlx`

_Importance: 3 · Confidence: 1_
