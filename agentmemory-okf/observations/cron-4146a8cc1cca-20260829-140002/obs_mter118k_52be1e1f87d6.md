---
type: Observation
title: Update Himalaya CLI usage patterns and troubleshooting
description: Correcting date filtering logic and IMAP stability notes
resource: agentmemory://observation/obs_mter118k_52be1e1f87d6
tags: ["Himalaya CLI", "IMAP stability", "date filtering", "cron triage", "observation"]
timestamp: 2026-08-29T19:03:42.209311+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_140002
importance: 5
confidence: 1
---
# Summary

The memory was updated to correct a misconception regarding the `after` flag in the Himalaya CLI. It now includes critical details about day-exclusivity, IMAP intermittent failures, and the correct way to filter by specific dates.

## Facts
- `himalaya envelope list --account default date <yyyy-mm-dd>` provides an exact-day filter and is stable across retries.
- `after <date>` is day-exclusive, meaning `after 2026-08-28` is required to fetch data for Aug 29.
- IMAP sessions occasionally return 0 rows with warnings (missing UNSEEN/unsolicited response); implement retries.
- Last-run marker is stored in ~/.hermes/email-triage-lastrun.txt (UTC ISO format).

## Concepts
- Himalaya CLI
- IMAP stability
- date filtering
- cron triage

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
