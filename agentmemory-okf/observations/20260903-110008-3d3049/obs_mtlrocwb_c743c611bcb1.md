---
type: discovery
title: Found cronjob_manage plugin tool for scheduling cron jobs
description: Tool search over 73 available tools returned the cron scheduling plugin plus fallback agentmemory tools
resource: agentmemory://observation/obs_mtlrocwb_c743c611bcb1
tags: ["cron scheduling", "cronjob_manage plugin tool", "tool discovery", "background job execution", "agentmemory tools", "discovery"]
timestamp: 2026-09-03T16:56:13.638702+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A tool search was performed to find how to create scheduled cron jobs, returning the `cronjob_manage` plugin tool as the primary match along with several mcp-agentmemory creation tools as secondary results. The key takeaway is the correct usage pattern for `cronjob_manage`: list jobs first to obtain job IDs, and treat `run` as fire-and-forget background execution rather than something to poll. This enables scheduling recurring script/prompt tasks without guessing identifiers.

## Facts
- Queries issued: "cronjob create schedule script" and "hermes cron create job"; 73 tools total available
- Primary match: `cronjob_manage` (source: plugin, source_name: cronjob), required param `action`
- `cronjob_manage` actions: create (schedules a job from a prompt and/or skills), list, update, pause, resume, remove (all by job_id), and run
- Must always `list` before update/pause/resume/remove — never guess job IDs
- `run` fires a job immediately in the BACKGROUND, returns a handle at once, and the outcome re-enters the conversation when done — do not wait or poll; optional `prompt` adds transient context
- Secondary matches are all mcp-agentmemory tools: memory_snapshot_create (git-versioned snapshot of memory state), memory_slot_create (requires `label`, rejects duplicates), memory_sketch_create (ephemeral action graph, requires `title`, auto-expires after TTL, promotable), memory_sentinel_create (event-driven watcher; requires `name`, `type`; types include webhook, timer, threshold, pattern, approval)
- Both queries returned identical match sets

## Concepts
- cron scheduling
- cronjob_manage plugin tool
- tool discovery
- background job execution
- agentmemory tools

_Importance: 4 · Confidence: 1_
