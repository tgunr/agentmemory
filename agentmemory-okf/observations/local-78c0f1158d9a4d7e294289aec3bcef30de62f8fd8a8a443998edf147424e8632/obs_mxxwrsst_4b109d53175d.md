---
type: CommandRun
title: Himalaya email envelope search for 2026-12-12
description: Searched default and gmail accounts via himalaya CLI
resource: agentmemory://observation/obs_mxxwrsst_4b109d53175d
tags: ["himalaya CLI", "email envelope search", "cron jobs", "IMAP", "commandrun"]
timestamp: 2026-12-21T23:30:55.757520+00:00
source: agentmemory
session_id: local-78c0f1158d9a4d7e294289aec3bcef30de62f8fd8a8a443998edf147424e8632
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search email envelope headers for messages dated 2026-12-21 across two accounts. The default account returned eight messages including cron syncoid-runner dataset jobs, Amazon order/delivery notifications, a Prime Video alert, and a marketplace post, while the gmail account returned no results. The command completed successfully in 2093ms with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default -p 2 -s 50 "date 2026-12-21" and same for gmail account
- Default account returned 8 emails dated 2026-12-21 including cron syncoid-runner jobs, Amazon orders, Prime Video, and marketplace listings
- Gmail account returned empty results
- Duration: 2093ms, exit code: 0, status: ok
- Task ID: cron:4146a8cc1cca:bad147fc71c3403eaed641c429b913be

## Concepts
- himalaya CLI
- email envelope search
- cron jobs
- IMAP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
