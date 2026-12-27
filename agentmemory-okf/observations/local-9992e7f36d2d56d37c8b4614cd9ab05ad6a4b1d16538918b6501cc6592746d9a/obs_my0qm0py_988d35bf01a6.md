---
type: CommandRun
title: Cron task searched location config and listed cron files
description: No Dallas/Plano/Texas/timezone matches in config; cron directory has job state files
resource: agentmemory://observation/obs_my0qm0py_988d35bf01a6
tags: ["cron scheduler", "Hermes profile config", "location configuration", "commandrun"]
timestamp: 2026-12-23T23:01:46.918320+00:00
source: agentmemory
session_id: local-9992e7f36d2d56d37c8b4614cd9ab05ad6a4b1d16538918b6501cc6592746d9a
importance: 2
confidence: 1
---
# Summary

A cron task searched Hermes configuration and SOUL.md for any location, timezone, or zip-code references and found none. It then inventoried the default profile cron directory, confirming existing cron job infrastructure and state files for email triage, admissions, deliveries, and external workers.

## Facts
- grep for "dallas|plano|frisco|carrollton|austin|houston|mckinney|texas|America/Chicago|America/Denver|zip.?code" in ~/.hermes/config.yaml, ~/.hermes/profiles/*/config.yaml, and ~/.hermes/profiles/default/SOUL.md returned no matches
- ~/.hermes/profiles/default/cron contains: admissions, catch_up_occurrences, deliveries.db, dispatch_held.json, email-inbox-triage, email-inbox-triage.state.json, email-triage-lastrun, email-triage-state.json, executions.db, external-workers
- Command exited 0 with no error

## Concepts
- cron scheduler
- Hermes profile config
- location configuration

## Files
- `~/.hermes/profiles/default/cron`

_Importance: 2 · Confidence: 1_
