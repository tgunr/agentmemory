---
type: CommandRun
title: Searched Apple Mail.app for serial number 81Y7788D
description: Ran grep in ~/Library/Mail/V10 to find emails containing the serial
resource: agentmemory://observation/obs_mtk9s9fy_0cefc367042a
tags: ["Apple Mail", ".emlx mailbox search", "serial number lookup", "软件序列号", "commandrun"]
timestamp: 2026-09-02T15:47:36.522168+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 4
confidence: 1
---
# Summary

Executed a terminal grep command in the Apple Mail.app V10 directory to locate emails containing serial number 81Y7788D. The search found two sent .emlx messages where the full serial 81Y7788D-2T40-42F8-247Z appears in the body, within the context of an application upgrade inquiry. This shows the serial was communicated via email, likely for software licensing or support purposes.

## Facts
- Command searched ~/Library/Mail/V10 recursively for string "81Y7788D"
- Found 2 .emlx files in Sent Messages.mbox containing the serial
- File 1: ./C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Sent Messages.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/0/3/Messages/30510.emlx
- File 2: ./C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Sent Messages.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/1/3/Messages/31244.emlx
- Serial appears as "81Y7788D-2T40-42F8-247Z" in email body text
- Context indicates email about upgrading an application
- Exit code 0, no errors

## Concepts
- Apple Mail
- .emlx mailbox search
- serial number lookup
- 软件序列号

## Files
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Sent Messages.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/0/3/Messages/30510.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Sent Messages.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/1/3/Messages/31244.emlx`

_Importance: 4 · Confidence: 1_
