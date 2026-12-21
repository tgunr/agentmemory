---
type: CommandRun
title: Gmail envelope search via himalaya CLI
description: Cron task searched Gmail for envelopes after 2026-12-18
resource: agentmemory://observation/obs_mxw6leki_65ea0b54ef09
tags: ["himalaya CLI email client", "Gmail envelope search", "cron task", "commandrun"]
timestamp: 2026-12-20T18:30:21.186999+00:00
source: agentmemory
session_id: local-a8d9c7052460ce709afc2ee9d479c2c32677043fc5d8b73bde5eb92b0487eb0b
importance: 4
confidence: 1
---
# Summary

A terminal command executed a himalaya CLI envelope search against a Gmail account for messages after 2026-12-18, returning JSON-formatted email header metadata. The search succeeded and displayed multiple envelopes with sender, recipient, subject, date, and size information before output truncation.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope search --account gmail -s 50 --json "after 2026-12-18" | head -100
- Command completed successfully in 1241ms with no errors
- Task ID: cron:4146a8cc1cca:76c2bf0b579343d3aea9f31261edc95c
- Returned JSON array of email envelopes including id, message-id, subject, from, to, date, size
- Sample emails: Hermes Agent replies, Nextdoor digest, Quora spaces, Microsoft Rewards
- Output was truncated after showing multiple envelope records

## Concepts
- himalaya CLI email client
- Gmail envelope search
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
