---
type: CommandRun
title: Inspect email file headers
description: Searching for Content-Type in an .emlx file
resource: agentmemory://observation/obs_mxo9kbcj_55a81a022b94
tags: ["email parsing", ".emlx format", "MBOX structure", "grep", "commandrun"]
timestamp: 2026-12-15T05:31:19.795542+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 3
confidence: 1
---
# Summary

The user ran a grep command to identify the content type and structure of a specific email message file. The output confirms the file is a plain text email with UTF-8 encoding.

## Facts
- Command executed: grep -a -n -E "Content-Type: text/plain|Content-Type: text/html|^$" on specific .emlx file
- Target file: /Users/davec/Library/Mail/V10/93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54/[Gmail].mbox/All Mail.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/5/2/Messages/252347.emlx
- File content contains "Content-Type: text/plain; charset=utf-8" at line 19

## Concepts
- email parsing
- .emlx format
- MBOX structure
- grep

## Files
- `/Users/davec/Library/Mail/V10/93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54/[Gmail].mbox/All Mail.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/5/2/Messages/252347.emlx`

_Importance: 3 · Confidence: 1_
