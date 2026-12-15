---
type: CommandRun
title: List Hermes Cron Jobs
description: Executing python script to parse cron job configuration
resource: agentmemory://observation/obs_mxnsh5l4_1d311ab233e2
tags: ["cron jobs", "automation", "hermes cron", "task scheduling", "commandrun"]
timestamp: 2026-12-14T21:32:58.888132+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 3
confidence: 1
---
# Summary

The user executed a python script via terminal to inspect the existing cron jobs in the Hermes system. This provides visibility into the scheduled automated tasks currently configured.

## Facts
- Parsed jobs from /Users/davec/.hermes/cron/jobs.json
- Jobs include: Daily Unfinished-Session Audit, agentmemory-okf-mirror, hermes-conversations-okf-mirror, nightly-okf-index, Morning briefing, Important-mail monitor, Evening wind-down, Workday start reminder, Kilo usage meter, shared-skills-sync, plex-support-reply-watch, and GPU price monitor
- All listed jobs currently have None as their workdir

## Concepts
- cron jobs
- automation
- hermes cron
- task scheduling

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 3 · Confidence: 1_
