---
type: CommandRun
title: Listed Hermes cron job store and located outputs for job 4146a8cc1cca
description: Terminal inspection of ~/.hermes/cron/ referencing cron job ID 4146a8cc1cca
resource: agentmemory://observation/obs_my0ahpu6_57ca52d6c7cf
tags: ["Hermes cron jobs", "cron job storage layout", "jobs.json backup files", "cron output history", "commandrun"]
timestamp: 2026-12-23T15:30:32.334428+00:00
source: agentmemory
session_id: local-c10a1e4bbcb3e49965c1e89a82bcca5ae4bce7e10b20ac6a4b285fd4f1caaa75
importance: 3
confidence: 1
---
# Summary

The agent inspected the Hermes cron storage directory to trace cron job 4146a8cc1cca, enumerating state files, backups, and saved run outputs. This establishes where job history and scheduled executions persist, useful for auditing or debugging recurring cron tasks.

## Facts
- Command executed: ls ~/.hermes/cron/ 2>/dev/null; grep -rl "4146a8cc1cca" ~/.hermes/cron/ 2>/dev/null | head
- Cron directory contains jobs.json, backup jobs.json.bak files (20260805, 20261005-0212, 20261215-okfworkdir, disable-kilo-models, disable-mail), executions.db, deliveries.db, notepad.db, and per-job output dirs
- Job 4146a8cc1cca has output files under /Users/davec/.hermes/cron/output/4146a8cc1cca/: 2026-12-23_01-01-28.md, 2026-12-23_04-30-58.md, 2026-12-23_06-01-03.md, 2026-12-23_00-02-36.md, 2026-12-22_09-02-47.md, 2026-12-22_18-32-05.md
- grep hits for the job ID also include jobs.json.bak-20261215-okfworkdir, jobs.json.bak-disable-kilo-models, jobs.json.bak-disable-mail, and usage_audit.jsonl
- Command exit code 0, no error; matched files are at absolute path /Users/davec/.hermes/cron/

## Concepts
- Hermes cron jobs
- cron job storage layout
- jobs.json backup files
- cron output history

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/Users/davec/.hermes/cron/jobs.json.bak-20261215-okfworkdir`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-kilo-models`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-mail`
- `/Users/davec/.hermes/cron/usage_audit.jsonl`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-23_01-01-28.md`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-23_04-30-58.md`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-23_06-01-03.md`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-23_00-02-36.md`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-22_09-02-47.md`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-22_18-32-05.md`

_Importance: 3 · Confidence: 1_
