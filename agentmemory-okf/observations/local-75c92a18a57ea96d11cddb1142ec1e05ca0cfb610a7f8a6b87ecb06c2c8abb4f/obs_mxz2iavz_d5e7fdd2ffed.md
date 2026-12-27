---
type: CommandRun
title: Listed Hermes cron jobs and prompts from jobs.json
description: Read ~/.hermes/cron/jobs.json via terminal heredoc
resource: agentmemory://observation/obs_mxz2iavz_d5e7fdd2ffed
tags: ["Hermes cron jobs", "OKF mirror", "AgentMemory", "commandrun"]
timestamp: 2026-12-22T18:59:16.511896+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 2
confidence: 1
---
# Summary

A terminal command parsed ~/.hermes/cron/jobs.json and printed each cron job's name with a truncated prompt. Most jobs have descriptive prompts; two (shared-skills-sync, prune-request-dumps) are empty. Several jobs note host-specific constraints (macOS osascript, mail access) limiting functionality on pve.local.

## Facts
- File read: ~/.hermes/cron/jobs.json
- Jobs found: Daily Unfinished-Session Audit, agentmemory-okf-mirror, hermes-conversations-okf-mirror, nightly-okf-index, Morning briefing, Evening wind-down, Workday start reminder, shared-skills-sync, prune-request-dumps, Important-mail monitor (pve)
- shared-skills-sync and prune-request-dumps have empty prompts
- Daily Unfinished-Session Audit is managed by no_agent script; Reminders write-back only works on Mac mini.local, pve.local skips that step
- Important-mail monitor runs on pve.local but mail access only exists on mini.local

## Concepts
- Hermes cron jobs
- OKF mirror
- AgentMemory

## Files
- `~/.hermes/cron/jobs.json`

_Importance: 2 · Confidence: 1_
