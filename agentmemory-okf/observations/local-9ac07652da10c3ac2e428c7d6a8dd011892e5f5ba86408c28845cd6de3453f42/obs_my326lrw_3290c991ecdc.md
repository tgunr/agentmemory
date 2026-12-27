---
type: CommandRun
title: Explored Hermes cron directory and searched for inbox triage jobs
description: Terminal command listing ~/.hermes/cron and grepping for email-inbox-triage references
resource: agentmemory://observation/obs_my326lrw_3290c991ecdc
tags: ["cron job scheduling", "inbox triage", "Hermes cron system", "email-inbox-triage", "commandrun"]
timestamp: 2026-12-25T14:01:15.452185+00:00
source: agentmemory
session_id: local-9ac07652da10c3ac2e428c7d6a8dd011892e5f5ba86408c28845cd6de3453f42
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to inspect the Hermes cron directory (~/.hermes/cron) and search for files referencing "email-inbox-triage" or "inbox triage". The listing revealed the cron database, job definitions, backup files, and dated output markdown files, confirming an active inbox triage cron job with historical execution outputs.

## Facts
- Command ran in 8876ms with status ok and no error
- Directory listing showed executions.db (1097728 bytes), jobs.json (21645 bytes), jobs.json backup files, admissions directory, ticker_last_success, ticker_heartbeat, usage_audit.jsonl, deliveries.db
- Grep found "email-inbox-triage" or "inbox triage" references in jobs.json backup files and output markdown files under /Users/davec/.hermes/cron/output/4146a8cc1cca/
- Output markdown files span dates from 2026-12-24 to 2026-12-25
- Task ID: cron:4146a8cc1cca:5345ffcfa70c4931b724cef188dcbc1b

## Concepts
- cron job scheduling
- inbox triage
- Hermes cron system
- email-inbox-triage

## Files
- `/Users/davec/.hermes/cron/executions.db`
- `/Users/davec/.hermes/cron/jobs.json`
- `/Users/davec/.hermes/cron/usage_audit.jsonl`
- `/Users/davec/.hermes/cron/deliveries.db`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-25_02-30-28.md`

_Importance: 5 · Confidence: 1_
