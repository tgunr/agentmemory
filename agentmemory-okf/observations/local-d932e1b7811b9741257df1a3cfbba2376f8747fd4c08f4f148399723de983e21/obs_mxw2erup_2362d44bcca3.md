---
type: CommandRun
title: Python script filters recent iCloud and Gmail emails by cutoff timestamp
description: Ran in terminal to print envelope details for messages after 2026-12-20T10:00:00-06:00
resource: agentmemory://observation/obs_mxw2erup_2362d44bcca3
tags: ["email envelope filtering", "Python JSON datetime parsing", "terminal command execution", "commandrun"]
timestamp: 2026-12-20T16:33:13.345446+00:00
source: agentmemory
session_id: local-d932e1b7811b9741257df1a3cfbba2376f8747fd4c08f4f148399723de983e21
importance: 4
confidence: 1
---
# Summary

A Python one-liner was run to scan iCloud and Gmail recent envelope JSON files in /tmp, filtering messages received on or after 2026-12-20T10:00:00-06:00 and printing date, sender, subject, id, and flags. Two messages matched: a promotional EasyBacker newsletter from iCloud and a reply about "Hermes Agent" from Gmail. The command completed successfully with no errors.

## Facts
- Command executed via terminal with 250ms duration, exit code 0, no error
- Parsed /tmp/icloud_recent.json and /tmp/gmail_recent.json JSON files
- Found one iCloud email: EasyBacker newsletter "AURELD: The Camp Lantern That Inflates Your Sleeping Pad" at 2026-12-20T16:18:48+00:00, id 369802, flagged seen
- Found one Gmail email: "Re: Hermes Agent" from davec@mac.com at 2026-12-20T10:01:30-06:00, id 114806, no flags
- Cutoff datetime was 2026-12-20T10:00:00-06:00; only messages at or after cutoff were printed

## Concepts
- email envelope filtering
- Python JSON datetime parsing
- terminal command execution

## Files
- `/tmp/icloud_recent.json`
- `/tmp/gmail_recent.json`

_Importance: 4 · Confidence: 1_
