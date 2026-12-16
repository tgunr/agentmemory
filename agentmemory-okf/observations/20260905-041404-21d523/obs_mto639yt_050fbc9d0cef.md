---
type: discovery
title: Hermes Cron Troubleshooting Skill
description: Documentation for fixing Hermes cron job failures
resource: agentmemory://observation/obs_mto639yt_050fbc9d0cef
tags: ["cron job troubleshooting", "inference config drift", "Hermes scheduler", "snapshot pinning", "discovery"]
timestamp: 2026-09-05T09:15:16.659621+00:00
source: agentmemory
session_id: 20260905_041404_21d523
importance: 7
confidence: 1
---
# Summary

The user retrieved the `hermes-cron-troubleshooting` skill documentation. This provides critical instructions for resolving cron job failures, specifically highlighting a bug in the `cronjob` CLI tool that requires manual editing of `jobs.json` to fix configuration drift.

## Facts
- Hermes cron jobs fail in two ways: scheduler-side errors or delivery errors.
- The "global inference config drifted" guardrail prevents unpinned jobs from running when default provider/model change.
- The `cronjob update` tool is broken; it does not write the `provider_snapshot` or `model_snapshot` fields required to fix drift.
- To fix config drift, `~/.hermes/cron/jobs.json` must be edited directly to set snapshot fields.
- Full tracebacks are stored in `cron/output/<job_id>/<timestamp>.md`, not in the `cronjob list` output.
- Delivery errors (status `ok` but `last_delivery_error` set) are handled by `bluebubbles-gateway`.

## Concepts
- cron job troubleshooting
- inference config drift
- Hermes scheduler
- snapshot pinning

## Files
- `~/.hermes/cron/jobs.json`
- `devops/hermes-cron-troubleshooting/SKILL.md`

_Importance: 7 · Confidence: 1_
