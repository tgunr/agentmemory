---
type: CommandRun
title: Listed iCloud mail envelopes page 2
description: himalaya envelope list for account default, page 2, page-size 25
resource: agentmemory://observation/obs_mxyqrnx2_8aa54e22842a
tags: ["himalaya CLI", "email envelope listing", "iCloud mail", "commandrun"]
timestamp: 2026-12-22T13:30:37.910054+00:00
source: agentmemory
session_id: local-0552a1a957d231ec97f516dca262522997e7845ff9d29e50f645a87d6c316106
importance: 3
confidence: 1
---
# Summary

The command fetched the second page of iCloud mail envelopes via himalaya. It returned a mix of automated Proxmox backup emails, newsletters, and Amazon order notifications; the displayed output was truncated before showing all 25 requested rows.

## Facts
- Command completed successfully in 1831 ms with no error.
- Output is a table of email envelopes and was truncated after at least 15 visible rows.
- Visible envelope IDs range from 369925 down to 369908.
- Includes Proxmox syncoid-runner cron emails for datasets rpool/ROOT/pve-1, dpool, alpha/documentation, beta/zips, alpha/www, and beta/3cl.
- Includes newsletters and retail messages from The 713 Evening, Aikido Security, Prime Video, Amazon.com, and Brian Roemmele.
- Also includes a Montgomery County "ANYTHING FOR SALE OR FREE" message.

## Concepts
- himalaya CLI
- email envelope listing
- iCloud mail

_Importance: 3 · Confidence: 1_
