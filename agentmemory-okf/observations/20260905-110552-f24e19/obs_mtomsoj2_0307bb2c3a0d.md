---
type: CommandRun
title: Created cron job to remind deleting old HF cache backup
description: One-time reminder scheduled in 7 days
resource: agentmemory://observation/obs_mtomsoj2_0307bb2c3a0d
tags: ["Hugging Face cache", "cron job scheduling", "disk space cleanup", "commandrun"]
timestamp: 2026-09-05T17:02:55.787026+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 4
confidence: 1
---
# Summary

A one-time cron job was created to remind the user in 7 days to delete the old Hugging Face cache backup at ~/.cache/huggingface, reclaiming ~8.7 GB. It will verify the backup's size and that /Volumes/AI/cache/huggingface still exists before recommending deletion, and will not delete without user confirmation.

## Facts
- Job ID: 5e2a5b13364c, name "Delete old HF cache backup"
- Schedule: once in 7d, next run 2026-09-12T12:02:55.750269-05:00
- Deliver: origin; enabled: true, state: scheduled
- Reminds user to remove ~/.cache/huggingface (~8.7 GB backup) after move to /Volumes/AI/cache/huggingface
- Reminder will verify folder size (du -sh) and confirm shared cache present; will not run rm without confirmation

## Concepts
- Hugging Face cache
- cron job scheduling
- disk space cleanup

## Files
- `~/.cache/huggingface`
- `/Volumes/AI/cache/huggingface`

_Importance: 4 · Confidence: 1_
