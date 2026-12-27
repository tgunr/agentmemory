---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran himalaya envelope list for gmail account, page size 25
resource: agentmemory://observation/obs_my08c4dj_efa3188fb3af
tags: ["himalaya CLI", "email envelope listing", "Gmail", "terminal command", "commandrun"]
timestamp: 2026-12-23T14:30:12.007944+00:00
source: agentmemory
session_id: local-4cd9e6d9765ecc8661b87e0ffd5ddaaf4eb22e00bf435d043673e7ca76a007ae
importance: 3
confidence: 1
---
# Summary

A terminal command listed the most recent Gmail envelopes using the himalaya CLI email client. The output was piped through head -40 and returned successfully in 681 ms, showing a mix of flagged and unflagged emails including a recurring Hermes Agent thread and several newsletters/alerts.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2>&1 | head -40
- Status: ok, duration 681 ms, no error
- Output shows email envelopes with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Multiple "Re: Hermes Agent" messages from davec@mac.com dated 2026-12-22 to 2026-12-23
- Flagged messages (*) from Makera, Quora Digest, Internxt, Harvey Tools, TurnKey GNU/Linux
- Message IDs observed range from 114933 to 114952

## Concepts
- himalaya CLI
- email envelope listing
- Gmail
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
