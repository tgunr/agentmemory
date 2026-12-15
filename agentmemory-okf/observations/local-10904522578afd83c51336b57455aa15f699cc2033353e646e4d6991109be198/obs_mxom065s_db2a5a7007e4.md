---
type: FileRead
title: Read scheduler.py in cron directory
description: Inspecting cron job initialization and session management
resource: agentmemory://observation/obs_mxom065s_db2a5a7007e4
tags: ["session management", "stateless channel", "ContextVar", "cron job scheduling", "session routing", "fileread"]
timestamp: 2026-12-15T11:19:34.960054+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

The agent read the cron scheduler implementation to understand how session context, working directories, and routing metadata are handled during automated job execution. This reveals the security boundaries between cron jobs and user-driven sessions.

## Facts
- HERMES_SESSION_* variables are intentionally not seeded from job["origin"] to prevent tools from impersonating the origin user.
- Cron jobs use a stateless channel (async_delivery=False) to ensure results return within the job's own turn.
- The workdir is resolved via _resolve_job_workdir and recorded via record_session_cwd using a specific task_id format.
- The task_id is constructed as: cron:{job_id}:{execution_id or uuid}.
- Implementation uses ContextVar for session management to avoid polluting shared environment variables like os.environ.

## Concepts
- session management
- stateless channel
- ContextVar
- cron job scheduling
- session routing

## Files
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`

_Importance: 5 · Confidence: 1_
