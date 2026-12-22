---
type: CommandRun
title: Checked remote agentmemory git state and local hermes cron jobs
description: SSH to pve.local plus local cron job status inspection
resource: agentmemory://observation/obs_mu72w79j_2db9ea4dcef3
tags: ["git mirror", "cron jobs", "hermes", "repository dirty state", "commandrun"]
timestamp: 2026-09-18T14:53:25.060666+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 4
confidence: 1
---
# Summary

Ran a read-only inspection over SSH to check the okf mirror git history and repository dirty state on pve.local, then queried local hermes cron job statuses. The agentmemory-okf bundle is clean while the parent repo is heavily modified, and one nightly cron job is failing.

## Facts
- SSH to davec@pve.local, path /beta/ai/agentmemory
- Latest git commits are okf mirrors dated 2026-09-18 and 2026-09-17
- agentmemory-okf subdirectory is clean (bundle_dirty=0)
- Parent repository has 2003 dirty files (parent_dirty=2003)
- Local cron config at /Users/davec/.hermes/cron/jobs.json lists 10 jobs
- Most cron jobs show last_run=None and last_status=ok
- One cron job, 'Delete old HF cache backup', has last_status=error

## Concepts
- git mirror
- cron jobs
- hermes
- repository dirty state

## Files
- `/beta/ai/agentmemory`
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 4 · Confidence: 1_
