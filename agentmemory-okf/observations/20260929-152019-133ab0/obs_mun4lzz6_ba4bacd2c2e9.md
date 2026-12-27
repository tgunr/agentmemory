---
type: FileRead
title: Kanban dispatcher settings resolver module
description: Read the embedded kanban dispatcher implementation covering config parsing, limits, and stale-task behavior
resource: agentmemory://observation/obs_mun4lzz6_ba4bacd2c2e9
tags: ["kanban dispatcher", "settings resolution", "Python dataclass", "SQLite database", "kanban DB", "fileread"]
timestamp: 2026-09-29T20:25:47.102310+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

The agent read a Python module that centralizes kanban dispatcher settings and board dispatch logic. The code defines a dataclass and resolver that parse configuration with defaults and validation, including concurrency limits, failure limits, stale timeouts, and corrupt SQLite markers. This matters because these settings control task spawning and recovery behavior in the gateway.

## Facts
- The file is /Users/davec/.hermes/hermes-agent/gateway/kanban_watchers_dispatcher.py and contains an embedded kanban dispatcher with settings resolution and per-tick board work.
- The module docstring states GatewayKanbanWatchersMixin._kanban_dispatcher_watcher owns the loop, singleton lock, and health telemetry, while this module handles kanban_db and resolved settings.
- It defines _DispatcherSettings with fields interval, max_spawn, max_in_progress, failure_limit, stale_timeout_seconds, reconcile_orphans, default_assignee, and max_in_progress_per_profile.
- _resolve_dispatcher_settings reads kanban config values, defaulting dispatch_interval_seconds to 60, coercing it to float, enforcing a minimum of 1.0, and logging warnings for invalid values.
- max_spawn is logged when set; max_in_progress comes from _positive_int_setting and is passed to kanban_db_dispatch.resolve_max_in_progress, with a memory-derived default used when unset.
- failure_limit defaults to kb.DEFAULT_FAILURE_LIMIT and must be at least 1, otherwise the default is used; stale_timeout_seconds of 0 disables stale detection.
- _CORRUPT_DB_MARKERS contains the strings file is not a database and database disk image is malformed, likely for corrupt SQLite database detection.
- _kbc and _kbd lazily import kanban_db_connect and kanban_db_dispatch from hermes_cli; the module also imports _board_slugs, _positive_int_setting, and logger from gateway.kanban_watchers_common.
- The read output was truncated around line 93, so later settings parsing and dispatcher logic were not visible.

## Concepts
- kanban dispatcher
- settings resolution
- Python dataclass
- SQLite database
- kanban DB

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/kanban_watchers_dispatcher.py`

_Importance: 5 · Confidence: 1_
