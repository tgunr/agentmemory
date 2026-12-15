---
type: CommandRun
title: System Health and Cron Job Status Check
description: Analyzing Hermes cron jobs and AgentMemory service health
resource: agentmemory://observation/obs_mxolz6g9_35cad7c47e81
tags: ["cron job monitoring", "RuntimeStoreError", "service health check", "circuit breaker pattern", "memory compression", "commandrun"]
timestamp: 2026-12-15T11:18:48.681661+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 6
confidence: 1
---
# Summary

The user ran a diagnostic script to audit Hermes cron jobs and AgentMemory service health. The audit revealed recurring 'RuntimeStoreError: invalid_params' errors in several cron jobs and high failure rates in AgentMemory's memory compression and summarization functions.

## Facts
- 12 total cron jobs: 8 successful (ok), 4 failed with 'RuntimeStoreError: invalid_params'
- Failed jobs include: Evening wind-down free-mix moa, agentmemory-okf-mirror, nightly-okf-index, and hermes-conversations-okf-mirror
- AgentMemory service (port 3111) is healthy (HTTP 200) with circuit breaker closed
- mem::compress function shows high failure count (67,657) relative to total calls (105,563)
- mem::summarize function shows high failure count (45,142) relative to total calls (54,583)
- Processes 'iii' and 'node dist/index.mjs' are running

## Concepts
- cron job monitoring
- RuntimeStoreError
- service health check
- circuit breaker pattern
- memory compression

## Files
- `~/.hermes/cron/jobs.json`
- `~/.agentmemory/.env`
- `~/.hermes/cron/output/9dfd463ca7d0/2026-12-14_03-01-28.md`

_Importance: 6 · Confidence: 1_
