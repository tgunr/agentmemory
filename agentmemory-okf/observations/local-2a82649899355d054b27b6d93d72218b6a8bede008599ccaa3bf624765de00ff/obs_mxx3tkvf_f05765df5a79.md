---
type: CommandRun
title: Himalaya Gmail envelope search executed via terminal
description: Searched Gmail for emails after 2026-12-19 using himalaya CLI
resource: agentmemory://observation/obs_mxx3tkvf_f05765df5a79
tags: ["email search", "himalaya CLI", "Gmail envelope search", "commandrun"]
timestamp: 2026-12-21T10:00:29.931123+00:00
source: agentmemory
session_id: local-2a82649899355d054b27b6d93d72218b6a8bede008599ccaa3bf624765de00ff
importance: 3
confidence: 1
---
# Summary

A terminal command searched Gmail via the himalaya CLI for email envelopes after 2026-12-19, returning a formatted table of results with IDs, flags, subjects, senders, dates, and sizes. The search completed successfully in 1781ms with no errors, surfacing recent correspondence including multiple Hermes Agent threads and various news digests.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 40 "after 2026-12-19" 2>&1 | head -60
- Duration: 1781 ms, status: ok, no error
- Task ID: cron:4146a8cc1cca:c7cf39a5eeb64420a4b381bad385443e
- Results included emails from Quora Digest, davec@mac.com (Re: Hermes Agent threads), Team Tailscale, and Nextdoor Local News
- Email dates ranged from 2026-12-20 to 2026-12-21

## Concepts
- email search
- himalaya CLI
- Gmail envelope search

_Importance: 3 · Confidence: 1_
