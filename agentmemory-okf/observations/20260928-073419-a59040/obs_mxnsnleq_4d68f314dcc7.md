---
type: CommandRun
title: Query cron job directory
description: Extracting workdir for specific cron job ID via python script
resource: agentmemory://observation/obs_mxnsnleq_4d68f314dcc7
tags: ["cron job configuration", "JSON parsing", "hermes cron", "commandrun"]
timestamp: 2026-12-14T21:37:59.330802+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 3
confidence: 1
---
# Summary

A python script was executed via terminal to parse a JSON file containing cron job configurations. This was done to identify the working directory associated with a specific job ID.

## Facts
- Cron jobs are stored in /Users/davec/.hermes/cron/jobs.json
- Target job ID is 4146a8cc1cca
- The workdir for this job is /Users/davec

## Concepts
- cron job configuration
- JSON parsing
- hermes cron

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 3 · Confidence: 1_
