---
type: CommandRun
title: himalaya CLI email search for Sanoid/Syncoid warnings
description: Cron task searched default mailbox for Critical Issues and Warnings subjects
resource: agentmemory://observation/obs_mxy12uq3_143ebf2dc945
tags: ["himalaya CLI", "email envelope search", "cron job", "Sanoid/Syncoid monitoring", "commandrun"]
timestamp: 2026-12-22T01:31:29.931714+00:00
source: agentmemory
session_id: local-f1ee9d22e2d1f4a2aae00f2b117f1a7a59125dab4b60de60ed52fd10f7c0c71d
importance: 4
confidence: 1
---
# Summary

A cron-triggered terminal command used the himalaya CLI to search the default mail account for emails with subjects "Critical Issues" and "Warnings". Only Warnings results returned, showing six Sanoid/Syncoid monitoring alert emails from root between Dec 16-21, 2026, indicating routine ZFS snapshot/replication monitoring activity.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya envelope search --account default --page-size 30 "subject Critical Issues"
- Second search: himalaya envelope search --account default --page-size 10 "subject Warnings"
- Duration: 2800 ms, exit code 0, status ok, no error
- Task ID: cron:4146a8cc1cca:50aaa88703fb4dde8c3233e6274a00fb
- Six "Sanoid/Syncoid Monitoring: Warnings" emails found from root, dated 2026-12-16 to 2026-12-21
- Email IDs: 369286, 369458, 369583, 369697, 369767, 369826; sizes ~8.85-9.11 KiB
- No visible results for "subject Critical Issues" search in output

## Concepts
- himalaya CLI
- email envelope search
- cron job
- Sanoid/Syncoid monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
