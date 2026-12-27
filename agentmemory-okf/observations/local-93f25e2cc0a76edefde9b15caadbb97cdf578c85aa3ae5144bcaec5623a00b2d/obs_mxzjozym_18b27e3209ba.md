---
type: CommandRun
title: Himalaya email envelope search for iCloud and Gmail
description: Searched both accounts for messages after 2026-12-20 via terminal
resource: agentmemory://observation/obs_mxzjozym_18b27e3209ba
tags: ["himalaya CLI email search", "cron monitoring emails", "envelope search", "commandrun"]
timestamp: 2026-12-23T03:00:22.414645+00:00
source: agentmemory
session_id: local-93f25e2cc0a76edefde9b15caadbb97cdf578c85aa3ae5144bcaec5623a00b2d
importance: 4
confidence: 1
---
# Summary

A terminal command searched email envelopes via himalaya CLI for both iCloud (default) and Gmail accounts after 2026-12-20. The iCloud search returned successfully showing system cron monitoring emails, security alerts, and newsletters from late December 2026. No errors occurred; Gmail results were not fully visible in the truncated output.

## Facts
- Command used himalaya envelope search with --account default and --account gmail, -s 60 -w 200, after 2026-12-20
- Status: ok, is_error: false, duration_ms: 2092, task_id: cron:4146a8cc1cca:8fd056d871f3407b9a1bd557de3c64ec
- iCloud results included cron jobs from root@pve (syncoid-runner), Sanoid/Syncoid monitoring alerts, Harbor Freight promo, Aikido digest, Houston Chronicle, Readwise Books, Chase security alert, Public Surplus
- Email dates ranged from 2026-12-21 to 2026-12-22; output truncated after partial display

## Concepts
- himalaya CLI email search
- cron monitoring emails
- envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
