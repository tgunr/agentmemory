---
type: CommandRun
title: Listed ~/.hermes/cron and ~/.hermes/cache directories
description: Post-tool-call output showing cron lock files, jobs, deliveries.db, dispatch_held.json, email triage state, and cache contents including schema caches and audio/browser dirs
resource: agentmemory://observation/obs_my2jxahi_5bd3fbe9f129
tags: ["directory listing", "system state inspection", "cron lock files", "hermes cache", "commandrun"]
timestamp: 2026-12-25T05:30:07.830203+00:00
source: agentmemory
session_id: local-df0026309cc64ffad14866c6edc6ccebc9e97ac89e1d27fb08978057378a5e46
importance: 3
confidence: 1
---
# Summary

A terminal command listed the contents of the Hermes cron and cache directories to inspect system state. The cron directory shows lock files, job state, a deliveries database, dispatch hold file, and email triage state. The cache directory contains schema cache temporary files and subdirectories for audio, blocked scripts, and browser data. This is a routine discovery operation with no errors.

## Facts
- Command: ls -la ~/.hermes/cron/ 2>/dev/null | head -30; echo "--- last run state ---"; ls -la ~/.hermes/cache/ 2>/dev/null | head -20
- Tool: terminal, status: ok, duration_ms: 195, error_message: null
- Task ID: cron:4146a8cc1cca:a411ab07815c47f08d20687f921c629f
- ~/.hermes/cron/ contains lock files (.fire-*.lock), .jobs.lock, .tick.lock, admissions/, catch_up_occurrences, deliveries.db, dispatch_held.json, email-inbox-triage/, email-triage-state.json
- ~/.hermes/cache/ contains .mcp_schema_cache_*.tmp files, audio/, banner_snapshot.json, blocked-scripts/, browser/
- Output was truncated after showing partial cache directory listing

## Concepts
- directory listing
- system state inspection
- cron lock files
- hermes cache

## Files
- `~/.hermes/cron/`
- `~/.hermes/cache/`

_Importance: 3 · Confidence: 1_
