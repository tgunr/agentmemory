---
type: CommandRun
title: Located cron job storage and inspected Hermes cron config
description: Searched ~/.hermes for cron job files and read config.yaml cron section
resource: agentmemory://observation/obs_mtoistjw_30ff5b3b3a85
tags: ["cron job storage", "Hermes config.yaml", "Chronos provider integration", "commandrun"]
timestamp: 2026-09-05T15:11:02.752934+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Searched Hermes directories for JSON files referencing specific cron jobs and identified the active cron jobs file plus backups. Then inspected config.yaml cron keys, revealing an empty provider and a Chronos integration pointed at the Nous Research portal.

## Facts
- Found active cron storage at /Users/davec/.hermes/cron/jobs.json containing searched cron names
- Two backup cron-jobs.json files exist under /Users/davec/.hermes/skills/.curator_backups/
- Config cron section: provider empty, chronos portal_url https://portal.nousresearch.com, wrap_response True

## Concepts
- cron job storage
- Hermes config.yaml
- Chronos provider integration

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
