---
type: CommandRun
title: Parse and sort iCloud/Gmail email digests by ID
description: Terminal command in /tmp reading ic.txt and gm.txt
resource: agentmemory://observation/obs_my0j2obj_ac4d5cffc84e
tags: ["email digest parsing", "box-drawing table parsing", "Python heredoc CLI", "commandrun"]
timestamp: 2026-12-23T19:30:47.071385+00:00
source: agentmemory
session_id: local-dadda32ffc2d298019e66da46eca353a6ffff8da0fa6f750a566e109ee6f698b
importance: 2
confidence: 1
---
# Summary

A Python script parsed two box-drawing email digest files (ic.txt for iCloud, gm.txt for Gmail), extracting rows delimited by '┆', filtering to those with at least 6 fields, sorting by ID, and printing ID/date/sender/subject. The iCloud portion shown begins at ID 369922 and was truncated before completion; Gmail portion was not shown in the captured output.

## Facts
- Command executed in /tmp: python3 heredoc parsing ic.txt ("iCloud") and gm.txt ("Gmail")
- Lines split on '┆' separator; rows with >=6 fields kept, sorted by first field (ID)
- Output prints ID, date, sender (truncated 20), and subject (truncated 85)
- iCloud digest IDs start at 369922 (2026-12-21) and continue through 369948+ (output truncated)
- Senders include Houston Chronicle, cron root@pve syncoid-runner, Harbor Freight, Readwise, Public Surplus, Chase, TikTok Shop, USAA, D-Wave, Medium, Kickstarter, Tractor Supply, TuneFab
- Command completed successfully (status ok, no error, 367ms)

## Concepts
- email digest parsing
- box-drawing table parsing
- Python heredoc CLI

## Files
- `/tmp/ic.txt`
- `/tmp/gm.txt`

_Importance: 2 · Confidence: 1_
