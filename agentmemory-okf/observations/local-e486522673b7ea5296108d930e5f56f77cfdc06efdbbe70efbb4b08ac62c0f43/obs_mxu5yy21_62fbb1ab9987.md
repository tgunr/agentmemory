---
type: CommandRun
title: Searched cron job backups for missing job ID 90fe00e4e84b
description: Verified job ID absence in backups and current jobs.json
resource: agentmemory://observation/obs_mxu5yy21_62fbb1ab9987
tags: ["cron job management", "jobs.json backup files", "hermes cron configuration", "commandrun"]
timestamp: 2026-12-19T08:37:21.001355+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 4
confidence: 1
---
# Summary

A terminal command checked multiple timestamped backup files of the Hermes cron jobs.json for job ID 90fe00e4e84b and confirmed it exists in none of them. The current jobs.json was also inspected and contains 10 different job IDs, confirming the target job ID is absent from both historical backups and current state. This matters because the referenced job appears to have been removed or never persisted in the cron configuration.

## Facts
- Command searched ~/.hermes/cron/jobs.json.bak-* files for ID '90fe00e4e84b' using grep -c
- All six backup files returned count 0: jobs.json.bak-20260805, jobs.json.bak-20260823, jobs.json.bak-20261005-0212, jobs.json.bak-20261215-okfworkdir, jobs.json.bak-disable-kilo-models, jobs.json.bak-disable-mail
- Current /home/davec/.hermes/cron/jobs.json contains 10 job IDs, none matching '90fe00e4e84b': 6be6f050b670, 9dfd463ca7d0, 4b310d35c4fd, df2ba22a5941, a9b330e497a5, 4146a8cc1cca, 579965e2d62f, d83aeb5238b5, 416d80c0427d, a698dc8ffaab
- Command exit code 0, no error; auto-approved via saved 'always' approval for script execution via -c flag

## Concepts
- cron job management
- jobs.json backup files
- hermes cron configuration

## Files
- `/home/davec/.hermes/cron/jobs.json`
- `/home/davec/.hermes/cron/jobs.json.bak-*`

_Importance: 4 · Confidence: 1_
