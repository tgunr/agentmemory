---
type: CommandRun
title: cron-jobs.json inspection failed on string items
description: Python script expected dict objects but JSON contains list of strings
resource: agentmemory://observation/obs_mtoiq7oq_5040ffc80c70
tags: ["JSON schema mismatch", "cron job configuration", "curator backups", "commandrun"]
timestamp: 2026-09-05T15:09:02.164285+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to inspect cron-jobs.json snapshot fields (provider_snapshot, model_snapshot, provider, model, name, id) for each job. The script reported "total jobs: 2" then crashed with AttributeError because the JSON list elements are strings rather than objects, so calling .get() on them failed. This indicates the backup file's structure differs from what the inspection code assumed.

## Facts
- File: /Users/davec/.hermes/skills/.curator_backups/2026-09-04T14-11-46Z/cron-jobs.json
- Total jobs count printed before crash: 2
- Error: AttributeError on j.get('name','') because j is a str, not a dict
- Exit code was 0 despite the Python traceback (error captured in output field)

## Concepts
- JSON schema mismatch
- cron job configuration
- curator backups

## Files
- `/Users/davec/.hermes/skills/.curator_backups/2026-09-04T14-11-46Z/cron-jobs.json`

_Importance: 4 · Confidence: 1_
