---
type: CommandRun
title: Himalaya email search for expiring/urgent emails
description: Searched default and gmail accounts for deadline/expiry-related emails after 2026-12-21
resource: agentmemory://observation/obs_my0dpxn6_64fdd3addf62
tags: ["email search", "himalaya CLI", "cron task", "commandrun"]
timestamp: 2026-12-23T17:00:54.546710+00:00
source: agentmemory
session_id: local-d76a6bf6bee3e754eb919aa9d0a55b9d207eae65b6dc2f038cda3230900eaace
importance: 4
confidence: 1
---
# Summary

A terminal command searched two email accounts using himalaya for time-sensitive emails. Only the default account matched, surfacing one Tractor Supply promotional email expiring tomorrow. This indicates deadlines/expirations are being monitored across email accounts, likely for a cron-based task.

## Facts
- Command used himalaya envelope search with --page-size 20 across accounts: default, gmail
- Search query matched subjects: deadline, action required, expire, expir, due, urgent after 2026-12-21
- default account returned 1 email: ID 370046 from Tractor Supply Company, subject "EXPIRES TOMORROW: Up to 50% off even MORE last-minute deals", dated 2026-12-23 13:09+00:00, size 110.34 KiB
- gmail account returned zero results (empty table)
- Command exit code: 0, no errors

## Concepts
- email search
- himalaya CLI
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
