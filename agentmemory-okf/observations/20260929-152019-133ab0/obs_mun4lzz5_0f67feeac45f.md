---
type: FileRead
title: Read Kanban dispatcher module source
description: Read first 200 lines of kanban_db_dispatch.py
resource: agentmemory://observation/obs_mun4lzz5_0f67feeac45f
tags: ["Kanban dispatcher", "respawn circuit breaker", "failure accounting", "worker log rotation", "import cycle breaking", "monkeypatching", "fileread"]
timestamp: 2026-09-29T20:25:47.102358+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 3
confidence: 1
---
# Summary

The read exposed the kanban dispatcher's core constants and responsibilities, especially failure limits, respawn guards, log rotation, and worker lifecycle timing. These details matter for tuning task retries and avoiding quota or rate-limit loops.

## Facts
- The file is a dispatcher module for Kanban tasks handling crash/stale/orphan detection, failure accounting, and a respawn circuit breaker.
- It provides memory-aware concurrency caps, a one-shot dispatch_once pass, worker spawning through _default_spawn, worker-log rotation, and a long-lived run_daemon loop.
- The module was split out of hermes_cli.kanban_db and reaches origin-resident helpers late-bound via _kb to break import cycles, preserving monkeypatching of kanban_db helpers.
- DEFAULT_FAILURE_LIMIT is 2 consecutive non-success attempts per task/profile before the task is parked in blocked with a reason to prevent retry storms.
- DEFAULT_LOG_ROTATE_BYTES is 2*1024*1024 (2 MiB) and DEFAULT_LOG_BACKUP_COUNT is 1 for worker logs at spawn time.
- KANBAN_TERMINAL_TIMEOUT_GRACE_SECONDS is 30, keeping wall-clock budget for a worker to observe terminal timeout and make a terminal board call before max_runtime_seconds kills it.
- TERMINAL_WORKER_REAP_GRACE_SECONDS is 120; a retained worker is reaped only after ended_at is at least this old, about two default dispatch ticks.
- _RESPAWN_BLOCKER_RE matches quota, rate limit, 429, 403, auth/authentication/authorization/authorisation/authz, unauthorized, forbidden, billing, subscription, access denied, permission denied, and invalid API key patterns to auto-block instead of retrying.
- The auth pattern is a curated list rather than an open auth stem to avoid matching ordinary words such as author/authoring that could park a healthy card, referenced as issue #117009.
- _RESPAWN_GUARD_SUCCESS_WINDOW is 3600 seconds, so a completed run in that window counts as recent proof and blocks re-spawn.
- DEFAULT_RATE_LIMIT_COOLDOWN_SECONDS is 300 and overridable via HERMES_KANBAN_RATE_LIMIT_COOLDOWN_SECONDS to prevent immediate re-spawn against the same quota wall.
- _RESPAWN_GUARD_PR_WINDOW is 86400 seconds and a GitHub pull-request URL in a comment blocks re-spawn.
- The module defines a DispatchResult dataclass for the outcome of a single dispatch pass.

## Concepts
- Kanban dispatcher
- respawn circuit breaker
- failure accounting
- worker log rotation
- import cycle breaking
- monkeypatching

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 3 · Confidence: 1_
