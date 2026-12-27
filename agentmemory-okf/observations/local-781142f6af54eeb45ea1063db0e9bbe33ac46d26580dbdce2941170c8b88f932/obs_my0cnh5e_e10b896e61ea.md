---
type: CommandRun
title: Searched cron tree for urgency references
description: Listed ~/.hermes/cron and grepped "urgency" in cron, config, and scripts
resource: agentmemory://observation/obs_my0cnh5e_e10b896e61ea
tags: ["cron", "urgency", "email inbox triage", "Hermes", "commandrun"]
timestamp: 2026-12-23T16:31:00.242005+00:00
source: agentmemory
session_id: local-781142f6af54eeb45ea1063db0e9bbe33ac46d26580dbdce2941170c8b88f932
importance: 3
confidence: 1
---
# Summary

Routine inspection located where the term "urgency" appears in the Hermes cron data. Matches were found in backup job configurations and historical cron output markdown files, not in the active config or scripts.

## Facts
- ~/.hermes/cron contains admissions, catch_up_occurrences, deliveries.db, dispatch_held.json, email-inbox-triage, email-inbox-triage.state.json, email-triage-lastrun, email-triage-state.json, executions.db, and inbox_triage_lastrun
- grep found "urgency" in 3 backup jobs.json files and 7 generated cron output markdown files
- No matches from ~/.hermes/config.yaml or ~/.hermes/scripts appeared in the grep results
- Command completed successfully with exit code 0

## Concepts
- cron
- urgency
- email inbox triage
- Hermes

## Files
- `/Users/davec/.hermes/cron/jobs.json.bak-20261215-okfworkdir`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-kilo-models`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-mail`
- `/Users/davec/.hermes/cron/output/a9b330e497a5/2026-11-18_08-01-03.md`
- `/Users/davec/.hermes/cron/output/a9b330e497a5/2026-11-24_08-00-50.md`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-23_01-01-28.md`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-23_04-30-58.md`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-23_06-01-03.md`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-23_00-02-36.md`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-22_18-32-05.md`

_Importance: 3 · Confidence: 1_
