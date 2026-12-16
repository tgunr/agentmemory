---
type: CommandRun
title: Search email envelopes via Himalaya
description: Running terminal command to find recent emails
resource: agentmemory://observation/obs_mxot750d_60fdcb129d79
tags: ["CLI email client", "himalaya", "email envelope search", "commandrun"]
timestamp: 2026-12-15T14:40:57.373010+00:00
source: agentmemory
session_id: local-4809ca9e5d3e2a7df49e6050e07d7f5c03882a417068cba356a3d2997e646e13
importance: 3
confidence: 1
---
# Summary

The user ran a terminal command using the Himalaya CLI to search for email envelopes received after 2026-12-14. The command returned a JSON list of recent communications for the default account.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default --json "after 2026-12-14"
- Retrieved several envelopes including subjects from Houston Chronicle, MultiBuild via Thangs, TargetDailyNews.com, Ground News, and USAA
- Results include email IDs, message IDs, dates, and senders

## Concepts
- CLI email client
- himalaya
- email envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
