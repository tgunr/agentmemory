---
type: CommandRun
title: Himalaya email search for 2026-12-24
description: Terminal command searched emails dated 2026-12-24 using himalaya CLI
resource: agentmemory://observation/obs_my20n0bt_cc811ea077a9
tags: ["himalaya CLI", "email envelope search", "terminal command", "commandrun"]
timestamp: 2026-12-24T20:30:15.401546+00:00
source: agentmemory
session_id: local-f229834ea438c3b3c61e650b9650635f0b58d1aa23b7789066f9c01d637521ed
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search email envelopes dated 2026-12-24 from the default account. The query returned a formatted table of roughly 15 messages with IDs, subjects, senders, timestamps, and sizes, confirming successful email retrieval for that date.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default -s 50 "date 2026-12-24" 2&>1 | head -60
- Tool: terminal, status: ok, duration: 1423ms
- Task ID: cron:4146a8cc1cca:d4f40c0ee96c40b5bd289534e55b5025
- Returned ~15 email envelopes from 2026-12-24 including senders like Robinhood, PayPal, USAA, Uber, Apple, Polymaker
- Output truncated after 14th row (370186 PlantSnap)

## Concepts
- himalaya CLI
- email envelope search
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
