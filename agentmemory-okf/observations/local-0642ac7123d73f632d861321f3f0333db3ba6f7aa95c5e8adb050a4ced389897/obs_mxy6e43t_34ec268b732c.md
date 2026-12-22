---
type: CommandRun
title: List Gmail email envelopes via Himalaya CLI
description: Terminal command listing recent Gmail messages
resource: agentmemory://observation/obs_mxy6e43t_34ec268b732c
tags: ["himalaya email CLI", "email envelope listing", "Gmail account integration", "commandrun"]
timestamp: 2026-12-22T04:00:13.385969+00:00
source: agentmemory
session_id: local-0642ac7123d73f632d861321f3f0333db3ba6f7aa95c5e8adb050a4ced389897
importance: 3
confidence: 1
---
# Summary

A terminal command used the Himalaya CLI client to list email envelopes from a Gmail account. The successful output showed message IDs, flags, subjects, senders, dates, and sizes, dominated by "Re: Hermes Agent" threads and several flagged items from newsletters and services.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 30
- Command completed successfully with status ok and duration 1171ms
- Most recent message ID 114877: "Re: Hermes Agent" from davec@mac.com dated 2026-12-21 21:31-06:00
- Multiple "Re: Hermes Agent" thread messages from davec@mac.com appear in the list
- Flagged messages (*) include IDs 114874, 114873, 114871, 114869, 114864, 114862
- Senders include Ground News, WebCatalog Inc, MyMiniFactory, Quora Digest, and Starlink

## Concepts
- himalaya email CLI
- email envelope listing
- Gmail account integration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
