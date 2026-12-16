---
type: CommandRun
title: List email envelopes via Himalaya
description: Querying imap account for recent messages
resource: agentmemory://observation/obs_mts6b8k9_3b89f88a1fe8
tags: ["IMAP", "CLI email client", "CI/CD failure notifications", "himalaya", "commandrun"]
timestamp: 2026-09-08T04:32:32.785895+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_233056
importance: 3
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the Himalaya CLI. The output provides a list of recent emails, including several failure notifications related to 'tgunr/hermes-agent' and 'tgunr/warp'.

## Facts
- Command used: himalaya envelope list --account default
- Found recent email with subject: [tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)
- Found recent email with subject: [tgunr/warp] Run failed at startup: Populate Build Cache - master (58464a2)
- IMAP warnings detected regarding missing UNSEEN OK responses and rectified text

## Concepts
- IMAP
- CLI email client
- CI/CD failure notifications
- himalaya

## Files
- `none`

_Importance: 3 · Confidence: 1_
