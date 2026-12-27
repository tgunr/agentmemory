---
type: CommandRun
title: List email envelopes via himalaya CLI
description: Terminal command listing default account emails, rows 25-120
resource: agentmemory://observation/obs_mxzwkag3_b75f20cadc09
tags: ["himalaya CLI", "email envelope listing", "cron notification", "syncoid-runner", "commandrun"]
timestamp: 2026-12-23T09:00:37.731026+00:00
source: agentmemory
session_id: local-0b2ffe407970f988a52e0cd253944826424c560bcec9a73649d1e4722c281845
importance: 2
confidence: 1
---
# Summary

The agent ran a terminal command to enumerate email envelopes using the himalaya CLI, piping output through sed to display rows 25 through 120. The listing shows messages delivered on 2026-12-22, mixing commercial newsletters (Amazon, LM Studio, TurboTax, TMDB) with system cron notifications from a Proxmox host running syncoid-runner on ZFS datasets. The command succeeded without errors.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account default --page-size 100 2>&1 | sed -n '25,120p'
- Command completed in 1985 ms with status ok and no error
- Listed envelope IDs roughly 370003 down to 369987 from 2026-12-22
- Senders include Amazon.com, LM Studio, Houston Chronicle, TurboTax, The Movie Database (TMDB), and Kickstarter-related newsletters
- Contains cron notifications from davec@carltontc.com for syncoid-runner on datasets beta/3cl and alpha/www

## Concepts
- himalaya CLI
- email envelope listing
- cron notification
- syncoid-runner

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
