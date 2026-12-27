---
type: CommandRun
title: Inspected cron job config for email-inbox-triage
description: Terminal grep of ~/.hermes/cron/jobs.json for a skill name and schedule keys
resource: agentmemory://observation/obs_mxyu1ecv_3d8a8b565e18
tags: ["Hermes cron jobs", "JSON schedule configuration", "email-inbox-triage skill", "terminal grep search", "commandrun"]
timestamp: 2026-12-22T15:02:10.927287+00:00
source: agentmemory
session_id: local-8323870671637168a770dfbb35d9cca287145ae068828d4180219946cef7ccd5
importance: 2
confidence: 1
---
# Summary

A terminal command searched the Hermes cron jobs JSON for the email-inbox-triage skill and for schedule fields. The result located the job entry plus ten schedule definitions, which is useful for auditing or updating cron automation.

## Facts
- Ran grep -n 'email-inbox-triage' ~/.hermes/cron/jobs.json | head followed by grep -n '"schedule"' ~/.hermes/cron/jobs.json | head -20
- email-inbox-triage appears at line 287 and again as the skill value at line 289 in ~/.hermes/cron/jobs.json
- schedule keys are present at lines 17, 65, 120, 177, 235, 301, 363, 427, 483, and 544 in ~/.hermes/cron/jobs.json
- Command exited with code 0 and no error; output duration was 127 ms

## Concepts
- Hermes cron jobs
- JSON schedule configuration
- email-inbox-triage skill
- terminal grep search

## Files
- `~/.hermes/cron/jobs.json`

_Importance: 2 · Confidence: 1_
