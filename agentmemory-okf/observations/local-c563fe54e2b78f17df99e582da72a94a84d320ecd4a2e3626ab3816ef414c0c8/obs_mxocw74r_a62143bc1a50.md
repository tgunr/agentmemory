---
type: Search
title: Search for email inbox triage cron history
description: Investigating 'Important-mail monitor' cron job failures
resource: agentmemory://observation/obs_mxocw74r_a62143bc1a50
tags: ["cron job monitoring", "email triage", "IMAP/SMTP connection error", "hermes cron", "himalaya config", "search"]
timestamp: 2026-12-15T07:04:33.051716+00:00
source: agentmemory
session_id: local-c563fe54e2b78f17df99e582da72a94a84d320ecd4a2e3626ab3816ef414c0c8
importance: 5
confidence: 1
---
# Summary

The search reveals a recurring connection error with the 'Important-mail monitor' cron job. This job is intended to triage emails but has been failing repeatedly, likely due to authentication or connection issues with the IMAP/SMTP source.

## Facts
- Cron job 'Important-mail monitor' (ID: 4146a8cc1cca) has failed 13 consecutive runs.
- Failure reason: `RuntimeError: Connection error.`
- The job uses `himalaya` for mail configuration located at `~/.config/himalaya/config.toml`.
- Logs are stored in `~/.hermes/cron/output/4146a8cc1cca/`.
- The job is designed to run silently (`[SILENT]`) when no action is needed.

## Concepts
- cron job monitoring
- email triage
- IMAP/SMTP connection error
- hermes cron
- himalaya config

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/cron/output/4146a8cc1cca/`

_Importance: 5 · Confidence: 1_
