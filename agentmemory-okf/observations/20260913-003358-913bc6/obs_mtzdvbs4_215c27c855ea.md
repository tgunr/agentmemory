---
type: CommandRun
title: List Hermes scheduled cron jobs
description: Inspecting active background tasks via hermes cron list
resource: agentmemory://observation/obs_mtzdvbs4_215c27c855ea
tags: ["cron jobs", "gateway restart", "sys.modules mismatch", "disk space exhaustion", "hermes cron", "commandrun"]
timestamp: 2026-09-13T05:38:30.617756+00:00
source: agentmemory
session_id: 20260913_003358_913bc6
importance: 6
confidence: 1
---
# Summary

The user checked the scheduled Hermes cron jobs to inspect system background tasks. The output revealed a mismatch in gateway modules due to an incomplete update and a critical disk space exhaustion error in the /tmp directory.

## Facts
- A warning indicates a previous `hermes update` did not restart gateways, potentially causing mixed `sys.modules`.
- Active jobs include: Daily Unfinished-Session Audit, agentmemory-okf-mirror, hermes-conversations-okf-mirror, and nightly-okf-index.
- The command failed to create a temporary file due to `No space left on device` error on `/tmp`.

## Concepts
- cron jobs
- gateway restart
- sys.modules mismatch
- disk space exhaustion
- hermes cron

## Files
- `~/.hermes`

_Importance: 6 · Confidence: 1_
