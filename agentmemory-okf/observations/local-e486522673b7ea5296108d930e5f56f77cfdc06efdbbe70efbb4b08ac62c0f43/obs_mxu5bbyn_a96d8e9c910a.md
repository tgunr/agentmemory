---
type: CommandRun
title: Listed 10 Hermes cron jobs and backup snapshots
description: Inspected /home/davec/.hermes/cron/jobs.json and related backups
resource: agentmemory://observation/obs_mxu5bbyn_a96d8e9c910a
tags: ["Hermes cron jobs", "JSON job registry", "cron backup snapshots", "terminal command approval", "commandrun"]
timestamp: 2026-12-19T08:18:59.279655+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 3
confidence: 1
---
# Summary

The agent inspected the Hermes cron registry to enumerate scheduled jobs and available backup snapshots. This establishes the current job inventory and recovery points for later cron maintenance or rollback work.

## Facts
- The command found 10 cron jobs in /home/davec/.hermes/cron/jobs.json; all printed status values as None.
- Job IDs and names: 6be6f050b670 Daily Unfinished-Session Audit; 9dfd463ca7d0 agentmemory-okf-mirror; 4b310d35c4fd hermes-conversations-okf-mirror; df2ba22a5941 nightly-okf-index; a9b330e497a5 Morning briefing; 4146a8cc1cca Important-mail monitor; 579965e2d62f Evening wind-down; d83aeb5238b5 Workday start reminder; 416d80c0427d shared-skills-sync; a698dc8ffaab prune-request-dumps.
- /home/davec/.hermes/cron/jobs.json is 20478 bytes, owned by davec:davec, mode 600, modified Dec 19 02:17.
- Backup files exist: jobs.json.bak-20260805 (7081 bytes, Aug 5 13:19), jobs.json.bak-20260823 (6727 bytes, Aug 23 03:18), jobs.json.bak-20261005-0212 (17736 bytes, Oct 5 02:10), jobs.json.bak-20261215-okfworkdir (23552 bytes, Dec 15 05:21), jobs.json.bak-disable-kilo-models (17888 bytes, Sep 13 00:41), and jobs.json.bak-disable-mail (17779 bytes, Sep 13 00:38).
- The terminal command was flagged for script execution via -e/-c and auto-approved by a prior always approval.

## Concepts
- Hermes cron jobs
- JSON job registry
- cron backup snapshots
- terminal command approval

## Files
- `/home/davec/.hermes/cron/jobs.json`
- `/home/davec/.hermes/cron/jobs.json.bak-20260805`
- `/home/davec/.hermes/cron/jobs.json.bak-20260823`
- `/home/davec/.hermes/cron/jobs.json.bak-20261005-0212`
- `/home/davec/.hermes/cron/jobs.json.bak-20261215-okfworkdir`
- `/home/davec/.hermes/cron/jobs.json.bak-disable-kilo-models`
- `/home/davec/.hermes/cron/jobs.json.bak-disable-mail`

_Importance: 3 · Confidence: 1_
