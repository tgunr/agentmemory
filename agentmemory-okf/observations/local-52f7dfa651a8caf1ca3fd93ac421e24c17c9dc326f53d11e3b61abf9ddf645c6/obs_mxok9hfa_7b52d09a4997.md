---
type: discovery
title: Investigate Email Triage Cron Job State
description: Inspecting cron job configurations and recent execution outputs
resource: agentmemory://observation/obs_mxok9hfa_7b52d09a4997
tags: ["cron job", "email triage", "watermark pattern", "urgency classifier", "discovery"]
timestamp: 2026-12-15T10:30:50.230803+00:00
source: agentmemory
session_id: local-52f7dfa651a8caf1ca3fd93ac421e24c17c9dc326f53d11e3b61abf9ddf645c6
importance: 5
confidence: 1
---
# Summary

Executed a series of terminal commands to inspect the state of the email triage cron job. This included reading last run watermarks, listing recent output files, and parsing the jobs.json configuration to understand the monitor's scheduling and logic.

## Facts
- The 'Important-mail monitor' (ID: 4146a8cc1cca) runs on a cron schedule of '*/30 * * * *' (every 30 minutes).
- Email triage uses a watermark system: queries INBOX after a specific 'query_date' to find new mail.
- The job uses the 'email-inbox-triage' skill and is configured to use 'kilo-auto/free' via 'kilocode' provider.
- Recent task outputs are stored as Markdown files in ~/.hermes/cron/output/a9b330e497a5/.
- The job prompt specifies filtering for urgent mail (needs reply today, manager/family, or deadlines) and using an urgency classifier.

## Concepts
- cron job
- email triage
- watermark pattern
- urgency classifier

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/email-triage-lastrun`
- `~/.hermes/cron/inbox_triage_lastrun`
- `~/.hermes/cron/output/a9b330e497a5/`

_Importance: 5 · Confidence: 1_
