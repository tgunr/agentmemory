---
type: CommandRun
title: Himalaya email envelope list (page-size 45)
description: Cron task listing recent emails from default account
resource: agentmemory://observation/obs_mxz5rpi0_bf1e9a675b83
tags: ["email listing", "himalaya CLI", "cron automation", "commandrun"]
timestamp: 2026-12-22T20:30:34.200052+00:00
source: agentmemory
session_id: local-9114ed19ef025a23fbca72fdb2f7a0e17a5780640e12698591d77f23c9a55913
importance: 2
confidence: 1
---
# Summary

A cron job invoked Himalaya to list the most recent 45 email envelopes from the default account. The listing succeeded and returned promotional/marketing emails from various senders dated around 2026-12-22, with output truncated to the last 40 lines.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 45
- Status: ok, no error, duration 1509ms
- Returned ~45 email envelopes with IDs ranging around 369975-369993
- Emails dated 2026-12-22 from various senders (Kickstarter, PlantSnap, TurboTax, TMDB, Amazon, DAV, etc.)
- Output was truncated (tail -40 applied)

## Concepts
- email listing
- himalaya CLI
- cron automation

_Importance: 2 · Confidence: 1_
