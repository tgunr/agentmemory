---
type: CommandRun
title: Himalaya envelope search for emails after 2026-12-22
description: Terminal command listing default account emails via /opt/homebrew/bin/himalaya
resource: agentmemory://observation/obs_my272mow_3988bf67a6f1
tags: ["Himalaya CLI", "email envelope search", "cron task", "commandrun"]
timestamp: 2026-12-24T23:30:21.920545+00:00
source: agentmemory
session_id: local-34a164184031a42286d9bf35d2d4c3fde906610b11d2ec0a298a7325b75cd601
importance: 3
confidence: 1
---
# Summary

A terminal command searched the default Himalaya mail account for envelopes after 2026-12-22, returning a table of recent messages mostly dated 2026-12-24. The command completed successfully in 1523ms with no errors, used for cron-driven email enumeration.

## Facts
- Command: echo "== default after 12-22 =="; /opt/homebrew/bin/himalaya envelope search --account default -s 100 'after 2026-12-22' 2&>1 | head -80
- Tool: terminal, task_id cron:4146a8cc1cca:08fab0f730674d7bbccd3a8cce9b2011, status ok, duration 1523ms, no error
- Search returned emails dated 2026-12-24 from senders including Robinhood, PayPal, USAA, Nextdoor, VEVOR, Houston Chronicle, Instagram, Uber, Apple, Polymaker, KSGadgets, Tractor Supply Company
- Output truncated at head -80; envelope fields include ID, FLAGS, SUBJECT, FROM, DATE, SIZE

## Concepts
- Himalaya CLI
- email envelope search
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
