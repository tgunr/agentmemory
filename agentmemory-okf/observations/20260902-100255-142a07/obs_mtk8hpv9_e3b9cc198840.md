---
type: CommandRun
title: Scanned Eufy.mbox mail archive for recent emails
description: Shell loop over *.emlx files in the Eufy mailbox using grep for headers
resource: agentmemory://observation/obs_mtk8hpv9_e3b9cc198840
tags: ["EMLX mail format", "mbox mail archive", "macOS Mail store", "header extraction with grep", "email search and triage", "commandrun"]
timestamp: 2026-09-02T15:11:24.976169+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 2
confidence: 1
---
# Summary

A terminal command enumerated EMLX messages in the Eufy mailbox and extracted header metadata to inspect recent correspondence. The scan covered late July through early August 2026 and revealed Anker support emails among the messages. Header gaps in the output suggest some messages lack those fields or the grep matched only the first available header.

## Facts
- Command searched ~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Eufy.mbox for *.emlx files and printed the first Subject, From, To, or Date line from each.
- Nine message files were found, dated from 2026-07-23 through 2026-08-09.
- Messages 208368, 208369, 208370, and 208371 show From: support@anker.com (Anker support).
- Many messages output only a Date or only a From header, with no Subject or To line visible in the grep results.
- The command completed with exit code 0.

## Concepts
- EMLX mail format
- mbox mail archive
- macOS Mail store
- header extraction with grep
- email search and triage

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Eufy.mbox`
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Eufy.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/8/0/2/Messages/208371.emlx`
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Eufy.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/8/0/2/Messages/208368.emlx`
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Eufy.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/1/2/Messages/212065.emlx`
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Eufy.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/0/1/2/Messages/210974.emlx`

_Importance: 2 · Confidence: 1_
