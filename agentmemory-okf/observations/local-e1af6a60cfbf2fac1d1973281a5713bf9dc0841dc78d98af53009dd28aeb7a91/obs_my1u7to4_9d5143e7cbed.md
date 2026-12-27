---
type: CommandRun
title: Himalaya search for Sanoid/Syncoid monitoring emails
description: Searched the default account mailbox for root emails with subject containing Sanoid on 2026-12-24
resource: agentmemory://observation/obs_my1u7to4_9d5143e7cbed
tags: ["Himalaya CLI", "email envelope search", "Sanoid/Syncoid monitoring", "mailbox alert triage", "commandrun"]
timestamp: 2026-12-24T17:30:29.236309+00:00
source: agentmemory
session_id: local-e1af6a60cfbf2fac1d1973281a5713bf9dc0841dc78d98af53009dd28aeb7a91
importance: 2
confidence: 1
---
# Summary

The command queried the default Himalaya account for emails from root whose subject includes Sanoid and found daily monitoring alerts for Sanoid/Syncoid from December 16-24, 2026. The result shows paired Critical Issues and Warnings messages across that period, with sizes around 8.4-9.1 KiB.

## Facts
- Command: cd /tmp; /opt/homebrew/bin/himalaya envelope search --account default 'from root and subject "Sanoid"' 2>&1 | head -20; exit code 0.
- Returned 16 matching envelope messages: 8 Critical Issues and 8 Warnings, all from root, dated 2026-12-16 through 2026-12-24.
- Critical IDs/dates/sizes: 369285 (2026-12-16, 8.46 KiB), 370020 (2026-12-23, 8.39 KiB), 369927 (2026-12-22, 8.43 KiB), 369766 (2026-12-20, 8.37 KiB), 369696 (2026-12-19, 8.44 KiB), 369827 (2026-12-21, 8.41 KiB), 370125 (2026-12-24, 8.41 KiB), 369584 (2026-12-18, 8.42 KiB).
- Warning IDs/dates/sizes: 369767 (2026-12-20, 8.85 KiB), 369286 (2026-12-16, 9.11 KiB), 369697 (2026-12-19, 8.91 KiB), 370019 (2026-12-23, 8.84 KiB), 369826 (2026-12-21, 8.89 KiB), 370126 (2026-12-24, 8.85 KiB), 369583 (2026-12-18, 8.97 KiB), 369928 (2026-12-22, 8.92 KiB).
- Search was limited by head -20 and displayed an himalaya table with ID, FLAGS, SUBJECT, FROM, DATE, and SIZE.

## Concepts
- Himalaya CLI
- email envelope search
- Sanoid/Syncoid monitoring
- mailbox alert triage

_Importance: 2 · Confidence: 1_
