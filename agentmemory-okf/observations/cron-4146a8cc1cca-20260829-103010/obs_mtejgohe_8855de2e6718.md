---
type: CommandRun
title: List recent email envelopes via himalaya CLI
description: Fetched envelopes after 2026-08-28 with row count check
resource: agentmemory://observation/obs_mtejgohe_8855de2e6718
tags: ["himalaya CLI", "email envelope listing", "GitHub Actions failure notification", "PIPESTATUS exit code check", "commandrun"]
timestamp: 2026-08-29T15:31:55.245992+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_103010
importance: 2
confidence: 1
---
# Summary

Dave ran a himalaya CLI query to list email envelopes received after 2026-08-28, confirming 5 messages with a clean exit code. Notable items are an unread Quora email and a GitHub Actions failure notification for tgunr/hermes-agent's "Install & Update E2E" workflow on main.

## Facts
- Command: cd /Users/davec && timeout 90 himalaya envelope list --account default after 2026-08-28 2>/dev/null | tail -n +4
- Uses himalaya email client CLI with account "default" and date filter "after 2026-08-28"
- tail -n +4 skips the first 3 header lines of output
- EXIT status reported via PIPESTATUS[0] was 0
- Total matching rows: 5
- Envelope 111925 is flagged (*) and unread: "Why is a PSA test not useful after the age of 70?" from Quora Digest 2026-08-29 14:20+00:00
- Envelope 111924: GitHub Actions failure "[tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)" from Dave Carlton 2026-08-29 06:11-07:00
- Other rows: Quora Suggested Spaces (111923), John at Taskade (111922), Quora Digest (111921)

## Concepts
- himalaya CLI
- email envelope listing
- GitHub Actions failure notification
- PIPESTATUS exit code check

## Files
- `/Users/davec`

_Importance: 2 · Confidence: 1_
