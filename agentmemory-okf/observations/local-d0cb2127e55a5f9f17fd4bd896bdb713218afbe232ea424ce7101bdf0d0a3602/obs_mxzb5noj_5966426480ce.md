---
type: CommandRun
title: Hermes cron weather lookup via wttr.in
description: Terminal grep of ~/.hermes config/cron plus external weather API call
resource: agentmemory://observation/obs_mxzb5noj_5966426480ce
tags: ["weather API", "wttr.in", "cron jobs", "Hermes configuration", "shell command", "commandrun"]
timestamp: 2026-12-22T23:01:23.107784+00:00
source: agentmemory
session_id: local-d0cb2127e55a5f9f17fd4bd896bdb713218afbe232ea424ce7101bdf0d0a3602
importance: 4
confidence: 1
---
# Summary

A terminal command recursively searched Hermes configuration and cron directories for weather-related references, listed the cron directory contents, and queried wttr.in for current weather. The location resolved to The Woodlands, Texas, US with light rain showers at 69°F. No weather settings were found in config.yaml, but several cron job and output files matched the search pattern.

## Facts
- Command searched ~/.hermes/cron, ~/.hermes/cron_jobs*, ~/.hermes/*.yaml, ~/.hermes/*.json for 'weather|forecast'
- Config grep for weather/location/home_city/city in ~/.hermes/config.yaml returned empty
- wttr.in returned: The Woodlands, Texas, US | Light rain shower | +69°F | 🌕
- Matching cron files include deliveries.db, jobs.json, jobs.json.bak-20261005-0212, jobs.json.bak-20261215-okfworkdir, and multiple output .md/.txt files
- ~/.hermes/cron directory contains: admissions, catch_up_occurrences, deliveries.db, dispatch_held.json, email-inbox-triage*, executions.db, external-workers
- Command duration 3004ms, exit code 0, no error

## Concepts
- weather API
- wttr.in
- cron jobs
- Hermes configuration
- shell command

## Files
- `/home/davec/.hermes/cron/deliveries.db`
- `/home/davec/.hermes/cron/jobs.json`
- `/home/davec/.hermes/cron/jobs.json.bak-20261005-0212`
- `/home/davec/.hermes/cron/jobs.json.bak-20261215-okfworkdir`
- `/home/davec/.hermes/cron/output/4146a8cc1cca_20261214_140326.txt`
- `/home/davec/.hermes/cron/output/a9b330e497a5/2026-12-19_08-01-34.md`
- `/home/davec/.hermes/cron/output/a9b330e497a5/2026-11-19_08-01-14.md`
- `/home/davec/.hermes/cron/output/a9b330e497a5/2026-11-08_08-01-30.md`
- `/home/davec/.hermes/cron/output/a9b330e497a5/2026-12-14_12-53-54.md`
- `/home/davec/.hermes/cron/output/a9b330e497a5/2026-11-15_08-02-53.md`
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
