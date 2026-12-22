---
type: CommandRun
title: Himalaya email search for 2026-12-21 returns 50 messages
description: Ran himalaya envelope search via terminal for account default
resource: agentmemory://observation/obs_mxxre564_906a1c7fb87b
tags: ["email search", "himalaya CLI", "cron task", "commandrun"]
timestamp: 2026-12-21T21:00:20.524169+00:00
source: agentmemory
session_id: local-1b52d22b09d20c1b083db8a84bb53d4ce7bdb20707546bdcd3c5f54f071d06c1
importance: 4
confidence: 1
---
# Summary

A terminal command searched the default email account using himalaya envelope search filtered by date 2026-12-21. The query found 50 messages, including system cron notifications and marketing mail, confirming successful email indexing and retrieval for that date.

## Facts
- Command searched emails by date 2026-12-21 using /opt/homebrew/bin/himalaya envelope search --account default
- Page-size 500 search returned 50 matching envelopes (grep count of '┆' characters)
- Exit code 0, no error; duration 2498 ms
- Sample results include cron job from root@pve (syncoid-runner) and SiriusXM promotional email
- Task ID: cron:4146a8cc1cca:3ef5e8829ec443608eca230626f8ff30; Tool call ID: call_f92fa05b7b16dd4ec8cd3ad0

## Concepts
- email search
- himalaya CLI
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
