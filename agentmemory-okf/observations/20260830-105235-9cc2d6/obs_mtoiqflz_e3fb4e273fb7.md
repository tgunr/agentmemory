---
type: CommandRun
title: Inspect cron-jobs backup JSON structure
description: Python one-liner examining /Users/davec/.hermes/skills/.curator_backups/2026-09-04T14-11-46Z/cron-jobs.json
resource: agentmemory://observation/obs_mtoiqflz_e3fb4e273fb7
tags: ["JSON inspection", "cron jobs", "Hermes skills", "scheduled tasks", "commandrun"]
timestamp: 2026-09-05T15:09:12.451100+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

A Python one-liner inspected a cron-jobs backup JSON file to determine its schema. The file is a dict containing a 'jobs' list and 'updated_at' timestamp. Each job is a dict with metadata including id, name, script, and provider/model fields, indicating scheduled task configuration for the Hermes skills system.

## Facts
- Top-level JSON is a dict with keys: ['jobs', 'updated_at']
- jobs is a list of dicts; first item id is '6be6f050b670', name is 'Daily Unfinished-Session Audit', script is 'unfinished_session_audit.py'
- Job dict fields include id, name, prompt, skills, skill, model, provider, provider_snapshot, model_snapshot, base_url, script, and no_agent script management flag
- Command exited with code 0 and no error

## Concepts
- JSON inspection
- cron jobs
- Hermes skills
- scheduled tasks

## Files
- `/Users/davec/.hermes/skills/.curator_backups/2026-09-04T14-11-46Z/cron-jobs.json`

_Importance: 3 · Confidence: 1_
