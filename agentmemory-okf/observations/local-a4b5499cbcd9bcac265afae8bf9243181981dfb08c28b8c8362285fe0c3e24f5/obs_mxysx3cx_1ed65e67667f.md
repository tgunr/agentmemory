---
type: CommandRun
title: Searched emails for Sanoid/Syncoid Monitoring alerts
description: Found 14 monitoring emails from 2026-12-16 to 2026-12-22
resource: agentmemory://observation/obs_mxysx3cx_1ed65e67667f
tags: ["Sanoid", "Syncoid", "ZFS monitoring", "email alerting", "commandrun"]
timestamp: 2026-12-22T14:30:50.433231+00:00
source: agentmemory
session_id: local-a4b5499cbcd9bcac265afae8bf9243181981dfb08c28b8c8362285fe0c3e24f5
importance: 3
confidence: 1
---
# Summary

A cron-triggered search retrieved Sanoid/Syncoid monitoring email alerts spanning six days. The results show a mix of "Critical Issues" and "Warnings" subjects sent daily by root, indicating ongoing ZFS snapshot/replication health notifications.

## Facts
- Command: himalaya envelope search for subject "Sanoid/Syncoid Monitoring" with page-size 20
- Returned 14 emails from sender root dated 2026-12-16 through 2026-12-22
- Subjects alternate between "Critical Issues" and "Warnings"
- Email IDs range from 369285 to 369928, sizes 8.37-9.11 KiB
- Exit code 0, no errors

## Concepts
- Sanoid
- Syncoid
- ZFS monitoring
- email alerting

_Importance: 3 · Confidence: 1_
