---
type: CommandRun
title: Himalaya envelope search across default and gmail accounts
description: Searched emails after 2026-12-18 ordered by date desc, page-size 60
resource: agentmemory://observation/obs_mxwg8v06_a2791b4948ff
tags: ["himalaya email client", "envelope search", "email account management", "cron monitoring alerts", "commandrun"]
timestamp: 2026-12-20T23:00:32.118830+00:00
source: agentmemory
session_id: local-7d3e7622df5689b2366d21633bac4220db49823cb3bc6e771fbadd3b155e1106
importance: 4
confidence: 1
---
# Summary

A terminal command used himalaya to search email envelopes across two accounts (default and gmail) for messages after 2026-12-18, sorted by date descending. The default account returned a mix of commercial emails, system cron notifications, and Sanoid/Syncoid monitoring alerts. The command completed successfully with no errors, though the output was truncated before showing the gmail account results.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope search --account $a --page-size 60 -w 260 "after 2026-12-18 order by date desc"
- Accounts searched: default, gmail
- Status: ok, duration: 3292ms, no error
- Default account results include emails from Costco, Harbor Freight, GoDaddy, cron syncoid-runner jobs, Sanoid/Syncoid monitoring, Kickstarter, and Trending Kickstarters
- Output was truncated; gmail account section not visible in the captured output

## Concepts
- himalaya email client
- envelope search
- email account management
- cron monitoring alerts

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
