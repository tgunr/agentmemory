---
type: file_edit
title: Update hermes-cron troubleshooting documentation
description: Expanding guidance on handling stale notifications and interrupted runs
resource: agentmemory://observation/obs_mxo7zwb2_56dff19d1270
tags: ["troubleshooting documentation", "cron job management", "idempotency", "hermes-cron", "file_edit"]
timestamp: 2026-12-15T04:47:27.566410+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The `hermes-cron` skill documentation was patched to include critical troubleshooting steps for false-positive failures, stale notifications, and interrupted runs. This prevents users from inadvertently recreating jobs that have already completed or acting on outdated error notices.

## Facts
- Added guidance to prevent double-running jobs by checking if a job was delivered despite registry loss.
- Added instruction to check for stale notifications using `hermes cron runs <id> --limit 4`.
- Added guidance for handling `interrupted` status with 0-byte output files by forcing a single run.

## Concepts
- troubleshooting documentation
- cron job management
- idempotency
- hermes-cron

_Importance: 5 · Confidence: 1_
