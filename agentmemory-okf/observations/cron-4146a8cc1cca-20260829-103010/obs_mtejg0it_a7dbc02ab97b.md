---
type: CommandRun
title: Verify himalaya envelope list "after" date filter returns recent mail
description: Testing date-based filtering in himalaya CLI for the default account
resource: agentmemory://observation/obs_mtejg0it_a7dbc02ab97b
tags: ["himalaya CLI email client", "envelope list date filter", "shell PIPESTATUS exit code capture", "commandrun"]
timestamp: 2026-08-29T15:31:24.189701+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_103010
importance: 3
confidence: 1
---
# Summary

The agent validated that himalaya's supported date query syntax ("after 2026-08-28") correctly returns only recent messages from the default account, with exit code 0. This confirms the date-filter syntax to use for subsequent email listing/processing workflows.

## Facts
- Command: himalaya envelope list --account default after 2026-08-28 piped to head -50, wrapped in timeout 60
- Filter worked: returned 5 recent envelopes dated 2026-08-29, EXIT: 0
- Envelope IDs returned: 111925 (Quora Digest, flagged *), 111924 ([tgunr/hermes-agent] Run failed: Install & Update E2E - main, 8630981, from Dave Carlton), 111923 (Quora Suggested Spaces), 111922 (Taskade), 111921 (Quora Digest)
- Output columns: ID, FLAGS, SUBJECT, FROM, DATE
- PIPESTATUS[0] used to capture the himalaya exit code rather than head's; stderr suppressed with 2>/dev/null

## Concepts
- himalaya CLI email client
- envelope list date filter
- shell PIPESTATUS exit code capture

_Importance: 3 · Confidence: 1_
