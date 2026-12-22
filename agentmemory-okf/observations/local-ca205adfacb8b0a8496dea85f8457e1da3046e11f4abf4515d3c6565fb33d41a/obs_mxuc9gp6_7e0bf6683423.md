---
type: CommandRun
title: Searched hermes config and cron for agentmemory hook references
description: Ran terminal grep commands across ~/.hermes config, env, kilo, and cron dirs; checked PVE backup job runs
resource: agentmemory://observation/obs_mxuc9gp6_7e0bf6683423
tags: ["cron jobs", "hermes", "agentmemory hooks/wrapper", "PVE backup", "commandrun"]
timestamp: 2026-12-19T11:33:29.418746+00:00
source: agentmemory
session_id: local-ca205adfacb8b0a8496dea85f8457e1da3046e11f4abf4515d3c6565fb33d41a
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command searched Hermes configuration and cron storage for references to agentmemory wrapper/hook packages, finding matches only in cron job files and their output logs but not in active config/env files. A follow-up check on PVE backup job 90fe00e4e84b showed no recorded execution attempts, suggesting the backup job has never run via cron.

## Facts
- Command searched ~/.hermes/config.yaml, ~/.hermes/.env, ~/.config/kilo for agentmemory-wrapper, agentmemory-hooks, agentmemory-standalone — no matches found
- Cron directory grep matched: /home/davec/.hermes/cron/jobs.json, jobs.json.bak-20261005-0212, jobs.json.bak-20261215-okfworkdir, and multiple output logs under /home/davec/.hermes/cron/output/df2ba22a5941/
- `hermes cron runs 90fe00e4e84b` returned "No cron execution attempts recorded." for PVE backup job
- Command exit code 0, duration 9074ms, no error

## Concepts
- cron jobs
- hermes
- agentmemory hooks/wrapper
- PVE backup

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/.env`
- `/home/davec/.config/kilo`
- `/home/davec/.hermes/cron/jobs.json`
- `/home/davec/.hermes/cron/jobs.json.bak-20261005-0212`
- `/home/davec/.hermes/cron/jobs.json.bak-20261215-okfworkdir`
- `/home/davec/.hermes/cron/output/df2ba22a5941`

_Importance: 5 · Confidence: 1_
