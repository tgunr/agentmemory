---
type: CommandRun
title: himalaya mailbox search for 2026-12-22 emails
description: Terminal command listing envelopes from the default mail account for one date
resource: agentmemory://observation/obs_mxzmwu1r_51056cc28539
tags: ["himalaya CLI", "email envelope search", "mail accounting", "terminal pipe filtering", "date filter", "commandrun"]
timestamp: 2026-12-23T04:30:26.847184+00:00
source: agentmemory
session_id: local-84feabe26f761f2572d6174ea321f96b60a6b2bed2db5e61e82b8f15bf31d5f5
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search the default mail account for envelopes dated 2026-12-22 and limited output to the last 40 lines. It completed successfully, but the large envelope table was truncated, so only a partial list of recent mail was captured.

## Facts
- Command run: /opt/homebrew/bin/himalaya envelope search --account default --page-size 100 'date 2026-12-22' 2>&1 | tail -40
- Command succeeded with exit status ok and no error; duration 3123 ms
- Output is a himalaya envelope table containing email ID, subject, sender, timestamp, and size for mail dated 2026-12-22
- Observed envelope IDs range from 369969 to 369991, but output was truncated by the tail/observation limit so the full list is incomplete
- Example entries include Blue States Keep Shrinking from Conservative HQ (2026-12-22 14:52+00:00, 41.26 KiB), TurboTax tax law notice (104.64 KiB), Amazon delivery notice Delivered 1 item: Computer Accessories (120.64 KiB), and TMDB welcome email (20.50 KiB)
- Other senders visible include Graphiqly, Bill O'Reilly, Melvin (Capital of One), DAV, Monk JCB, Kickstargogo, CL Search Alerts, and The Movie Database (TMDB)

## Concepts
- himalaya CLI
- email envelope search
- mail accounting
- terminal pipe filtering
- date filter

_Importance: 2 · Confidence: 1_
