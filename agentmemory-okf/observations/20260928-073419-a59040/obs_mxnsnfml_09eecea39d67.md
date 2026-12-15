---
type: discovery
title: Skill discovery: hermes-cron
description: Information on diagnosing and repairing Hermes cron job failures
resource: agentmemory://observation/obs_mxnsnfml_09eecea39d67
tags: ["inference-config drift", "cron job scheduling", "provider snapshot", "model snapshot", "Hermes CLI", "discovery"]
timestamp: 2026-12-14T21:37:51.837476+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 6
confidence: 1
---
# Summary

The user discovered the `hermes-cron` skill documentation, which explains how to handle cron jobs that fail due to provider or model drift. It highlights a critical distinction between the `cronjob update` tool (which doesn't work for pinning) and the `hermes cron edit` CLI command.

## Facts
- Hermes cron jobs are managed by the `cronjob` tool and stored in `~/.hermes/cron/jobs.json`.
- A common failure mode is "inference-config drift" where the global config differs from the job's stored snapshots.
- The error "Skipped to prevent unintended spend: global inference config drifted" indicates a safety guardrail.
- The `cronjob update` tool fails to pin provider/model snapshots correctly.
- The correct fix for pinning is using the CLI command: `hermes cron edit <job_id> --provider <provider> --model <model>`.

## Concepts
- inference-config drift
- cron job scheduling
- provider snapshot
- model snapshot
- Hermes CLI

## Files
- `~/.hermes/cron/jobs.json`

_Importance: 6 · Confidence: 1_
