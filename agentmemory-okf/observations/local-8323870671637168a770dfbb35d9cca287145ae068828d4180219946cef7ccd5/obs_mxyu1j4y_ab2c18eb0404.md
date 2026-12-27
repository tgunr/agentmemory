---
type: CommandRun
title: Cron job config excerpt from jobs.json
description: Terminal sed read of ~/.hermes/cron/jobs.json lines 295-320
resource: agentmemory://observation/obs_mxyu1j4y_ab2c18eb0404
tags: ["cron job configuration", "JSON job definitions", "cron expression", "scheduled task status", "Hermes cron", "commandrun"]
timestamp: 2026-12-22T15:02:17.122923+00:00
source: agentmemory
session_id: local-8323870671637168a770dfbb35d9cca287145ae068828d4180219946cef7ccd5
importance: 3
confidence: 1
---
# Summary

A terminal command inspected lines 295-320 of the Hermes cron jobs JSON. The excerpt shows an enabled every-30-minute cron job with 1362 completions and a successful last run, with the next run set for 2026-12-22 09:30 -06:00. This confirms the job is scheduled and healthy in the current config snapshot.

## Facts
- Ran terminal command `sed -n '295,320p' ~/.hermes/cron/jobs.json`; exit_code 0, status ok, duration 136 ms.
- The excerpt describes a cron job with schedule kind `cron`, expr and display `*/30 * * * *`, enabled true, and state `scheduled`.
- `repeat.times` is null and `repeat.completed` is 1362.
- Timestamps: created_at `2026-08-23T04:45:26.495084-05:00`, next_run_at `2026-12-22T09:30:00-06:00`, last_run_at `2026-12-22T08:33:29.914734-06:00`.
- Run status fields: last_status `ok`, last_error null, last_delivery_error null; script null, no_agent false, monitor_script/url/state null, context_from null.
- Task id `cron:4146a8cc1cca:88cbcdc12ecf4f66a67b4fa9a6a91696`; tool_call_id `call_7a2e085b8b4f2d3ea1e1df0e`.

## Concepts
- cron job configuration
- JSON job definitions
- cron expression
- scheduled task status
- Hermes cron

## Files
- `~/.hermes/cron/jobs.json`

_Importance: 3 · Confidence: 1_
