---
type: CommandRun
title: Himalaya email envelope list retrieved
description: Listed 15 envelopes for default account via terminal
resource: agentmemory://observation/obs_mxzgh096_1a7f6b4d0b47
tags: ["himalaya", "email CLI", "terminal command", "commandrun"]
timestamp: 2026-12-23T01:30:10.698617+00:00
source: agentmemory
session_id: local-f9ae494333824a338bbb90976d32c3cf61c714d740ba54ef37db070c989bef12
importance: 3
confidence: 1
---
# Summary

A terminal command used himalaya to list email envelopes for the default account, returning a table of 15 messages. The list spans IDs 369998 to 370012 and includes personal, commercial, and automated cron notifications. The operation succeeded, showing CLI-based email access is functional.

## Facts
- Executed `/opt/homebrew/bin/himalaya envelope list --account default --page-size 15` with exit code 0
- Command completed in 1203 ms with no error
- Most recent email ID 370012: "Just want to pay and be done?" from Klarna, dated 2026-12-23 01:02+00:00
- Results include cron job notifications, Amazon shipping alerts, political updates, and promotional emails

## Concepts
- himalaya
- email CLI
- terminal command

_Importance: 3 · Confidence: 1_
