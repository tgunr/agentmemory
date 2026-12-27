---
type: CommandRun
title: Himalaya email envelope list (20 recent)
description: Routine inbox check via himalaya v2.1.0 on default account
resource: agentmemory://observation/obs_mxzyouji_9e7a33249ef1
tags: ["email monitoring", "Sanoid/Syncoid ZFS monitoring", "himalaya CLI", "commandrun"]
timestamp: 2026-12-23T10:00:09.630530+00:00
source: agentmemory
session_id: local-b41be683459808cc55cd0f695f3c11bd83ee35217d833439e0fbf98dd83c9592
importance: 3
confidence: 1
---
# Summary

Ran himalaya to fetch the 20 most recent inbox envelopes. The listing includes routine marketing/newsletter mail plus infrastructure monitoring alerts (Sanoid/Syncoid critical issues and warnings) and several syncoid-runner cron notifications that may warrant follow-up. No errors occurred.

## Facts
- Himalaya v2.1.0 (macos aarch64) used to list 20 recent envelopes from default account
- Notable monitoring alerts: Sanoid/Syncoid "Critical Issues" (ID 370020) and "Warnings" (ID 370019) from root, plus cron syncoid-runner cleanup emails (IDs 370016, 370015, 370014)
- Other recent mail: USAA debit alert, Fidelity Investments (COHEN & STEERS), Smithery security notice, Harbor Freight deals, Klarna, Polymaker, Houston Chronicle, Northridge Recommendation Posts
- Command exited successfully (status ok, no error)

## Concepts
- email monitoring
- Sanoid/Syncoid ZFS monitoring
- himalaya CLI

_Importance: 3 · Confidence: 1_
