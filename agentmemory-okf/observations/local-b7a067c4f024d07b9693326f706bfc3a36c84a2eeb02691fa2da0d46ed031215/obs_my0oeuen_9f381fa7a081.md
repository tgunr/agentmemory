---
type: CommandRun
title: himalaya email inbox listing (25 recent messages)
description: Routine email check via himalaya v2.1.0 on default account
resource: agentmemory://observation/obs_my0oeuen_9f381fa7a081
tags: ["email triage", "himalaya CLI", "cron syncoid", "commandrun"]
timestamp: 2026-12-23T22:00:12.911089+00:00
source: agentmemory
session_id: local-b7a067c4f024d07b9693326f706bfc3a36c84a2eeb02691fa2da0d46ed031215
importance: 2
confidence: 1
---
# Summary

Ran himalaya to list the 25 most recent inbox envelopes. Output is routine email traffic dominated by holiday marketing plus a few operational items (cron syncoid notifications, USAA debit alert, utility bill notice, Halo collar return). No errors; command succeeded in ~2.25s.

## Facts
- himalaya version 2.1.0 (macos aarch64, rustls-ring, +gmail +imap +jmap)
- Command: himalaya envelope list --account default --page-size 25
- 25 envelopes returned, IDs 370096-370110 visible (truncated)
- Notable: Cron syncoid-runner cleanup emails for datasets alpha/www and beta/3cl from davec@carltontc.com
- Notable: USAA debit alert, Sam Houston Electric Co-op bills available, Halo Collar return received
- Mix of promotional/holiday marketing emails (Ezee Fiber, Setapp, ROCKLER, Military Star, Anova, etc.)

## Concepts
- email triage
- himalaya CLI
- cron syncoid

_Importance: 2 · Confidence: 1_
