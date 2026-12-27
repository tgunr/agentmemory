---
type: CommandRun
title: Himalaya Gmail search reveals Cron Daemon as top sender
description: Terminal command searched Gmail All Mail after 2026-12-22 and aggregated sender counts
resource: agentmemory://observation/obs_my16nd4c_ee420922a8f4
tags: ["email search", "himalaya CLI", "Gmail IMAP", "shell pipeline aggregation", "commandrun"]
timestamp: 2026-12-24T06:30:43.500620+00:00
source: agentmemory
session_id: local-1dcefbcdf10f8fe9f6bbe21962d154d96fa9166c6c5a3d31982533318e100146
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search Gmail's All Mail folder for messages after December 22, 2026, then aggregated results by sender and date using shell utilities. Cron Daemon emerged as the most frequent sender with 5 messages on December 23 at 04:00-06:00, followed by xTool and Atomm with 2 each. The command ran successfully in 950ms with no errors.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope search --account gmail -m "[Gmail]/All Mail" -s 60 "after 2026-12-22 order by date desc"
- Piped output through awk, sort, and uniq -c to count emails by sender and date
- Top sender: Cron Daemon with 5 emails on 2026-12-23 04:00-06:00
- xTool and Atomm each had 2 emails on 2026-12-23; root and davec@mac.com had multiple single entries
- Command completed successfully with exit code 0, no error, duration 950ms
- Task ID: cron:4146a8cc1cca:ab3d71f19bfd49afb6e3f1b067a0ea52

## Concepts
- email search
- himalaya CLI
- Gmail IMAP
- shell pipeline aggregation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
