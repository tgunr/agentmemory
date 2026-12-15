---
type: Error
title: File read error: emlx not found
description: Attempted to read an email message file from the Mail directory
resource: agentmemory://observation/obs_mxo9j5qr_4a67d5002b2f
tags: ["file not found", "mbox directory structure", "emlx email format", "error"]
timestamp: 2026-12-15T05:30:25.875183+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 3
confidence: 0.9
---
# Summary

An attempt to read a specific .emlx file within a macOS Mail .mbox directory failed because the file does not exist at the specified location. This prevents the retrieval of email content for the given task.

## Facts
- The tool read_file failed with a "File not found" error.
- Target path: /Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/3/6/368881.emlx

## Concepts
- file not found
- mbox directory structure
- emlx email format

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/3/6/368881.emlx`

_Importance: 3 · Confidence: 0.9_
