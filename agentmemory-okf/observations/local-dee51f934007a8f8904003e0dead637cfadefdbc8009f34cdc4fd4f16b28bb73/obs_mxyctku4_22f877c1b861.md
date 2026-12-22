---
type: CommandRun
title: List email envelopes via himalaya CLI
description: Terminal command listing default account email headers
resource: agentmemory://observation/obs_mxyctku4_22f877c1b861
tags: ["himalaya email CLI", "IMAP envelope listing", "Sanoid/Syncoid monitoring", "commandrun"]
timestamp: 2026-12-22T07:00:12.604728+00:00
source: agentmemory
session_id: local-dee51f934007a8f8904003e0dead637cfadefdbc8009f34cdc4fd4f16b28bb73
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list 25 envelopes from the default account. The output showed system monitoring alerts, Proxmox VE cron job results, and marketing emails spanning December 21-22, 2026. The command succeeded in 1861ms with no errors.

## Facts
- Ran `/opt/homebrew/bin/himalaya envelope list --account default --page-size 25 2>&1 | head -60` via terminal tool
- Command completed successfully in 1861ms with no error
- Output is a table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Included Sanoid/Syncoid monitoring warnings and critical issues from root dated 2026-12-22
- Included cron job emails from root@pve for syncoid-runner datasets on 2026-12-21
- Email IDs observed range from 369915 to 369928 with sizes from 9.53 KiB to 153.40 KiB

## Concepts
- himalaya email CLI
- IMAP envelope listing
- Sanoid/Syncoid monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
