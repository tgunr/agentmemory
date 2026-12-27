---
type: CommandRun
title: Inspected Hermes cron files for urgency references
description: Terminal command listed cron directory and searched backups/output for "urgency"
resource: agentmemory://observation/obs_mxyu0a42_280084daafbf
tags: ["cron", "urgency", "Hermes", "email inbox triage", "commandrun"]
timestamp: 2026-12-22T15:01:18.770299+00:00
source: agentmemory
session_id: local-8323870671637168a770dfbb35d9cca287145ae068828d4180219946cef7ccd5
importance: 3
confidence: 1
---
# Summary

The command inventoried the Hermes cron directory and located files containing "urgency", primarily backup job definitions and historical cron output. This provides read-only context about which cron artifacts reference urgency without modifying anything.

## Facts
- Command completed successfully with exit code 0.
- The ~/.hermes/cron directory contains admissions, catch_up_occurrences, deliveries.db, dispatch_held.json, email-inbox-triage, state files, executions.db, and output directories.
- Case-insensitive search for "urgency" matched three jobs.json backup variants and multiple cron output markdown files.
- No match was reported for ~/.hermes/config.yaml.

## Concepts
- cron
- urgency
- Hermes
- email inbox triage

## Files
- `/Users/davec/.hermes/cron/jobs.json.bak-20261215-okfworkdir`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-kilo-models`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-mail`
- `/Users/davec/.hermes/cron/output/a9b330e497a5/2026-11-18_08-01-03.md`
- `/Users/davec/.hermes/cron/output/a9b330e497a5/2026-11-24_08-00-50.md`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-22_07-30-48.md`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-22_06-00-51.md`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-21_11-31-39.md`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-21_20-01-36.md`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-22_02-00-47.md`

_Importance: 3 · Confidence: 1_
