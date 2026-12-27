---
type: CommandRun
title: Inspected ~/.hermes/cron directory state and inbox references
description: Terminal command listing cron lock files, backups, output files, and profile cron dirs
resource: agentmemory://observation/obs_mxzd9i7v_68c2522b0cf0
tags: ["cron job state inspection", "Hermes cron directory", "cron lock files", "commandrun"]
timestamp: 2026-12-23T00:00:21.883916+00:00
source: agentmemory
session_id: local-acd04289c7d3964d41c2c2688ac94a44c7f3a0fffe1fdb2a108482d456f861a2
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the Hermes cron directory to understand its state. It revealed lock files, backup files indicating disabled features (kilo-models, mail), dated output files referencing "inbox", retired cron directories from Dec 14 2026, and cron directories for multiple profiles. This provides context about the cron job system's configuration and history.

## Facts
- Command ran against ~/.hermes/cron with 694ms duration, exit code 0
- Directory contains many .fire-*.lock files dated Aug 2026 - Dec 2026
- Backup files found: jobs.json.bak-20261215-okfworkdir, jobs.json.bak-disable-kilo-models, jobs.json.bak-disable-mail
- Output files containing "inbox" exist under ~/.hermes/cron/output/a9b330e497a5/ with dates 2026-11-29 through 2026-12-22
- Retired cron directories found under ~/.hermes/_retired/ dated 2026-12-14
- Profile cron directories exist under ~/.hermes/profiles/ for develop, mini, free, 3cl, desktop, documents, ctc, systems
- Task ID: cron:4146a8cc1cca:7a42f5fc7fa94055958393383664db57

## Concepts
- cron job state inspection
- Hermes cron directory
- cron lock files

## Files
- `/Users/davec/.hermes/cron`
- `/Users/davec/.hermes/cron/jobs.json.bak-20261215-okfworkdir`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-kilo-models`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-mail`
- `/Users/davec/.hermes/cron/output/a9b330e497a5/`
- `/Users/davec/.hermes/profiles/`

_Importance: 4 · Confidence: 1_
