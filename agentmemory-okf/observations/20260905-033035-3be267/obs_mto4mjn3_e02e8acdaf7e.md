---
type: FileRead
title: Inspect origin/main gateway/run.py constants and auth/session helpers
description: Reading two line ranges (3880-3965, 6850-6925) of gateway/run.py from origin/main via git show
resource: agentmemory://observation/obs_mto4mjn3_e02e8acdaf7e
tags: ["crash recovery auto-resume", "supervised restart budget", "profile-scoped authorization", "session source LRU cache", "busy slash command rejection", "AsyncSessionStore facade", "gateway runner lifecycle", "fileread"]
timestamp: 2026-09-05T08:34:16.428074+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 6
confidence: 1
---
# Summary

This read pulled the restart/supervision constants and profile-scoped authorization and session-source caching helpers from origin/main's gateway/run.py. It documents the crash-recovery auto-resume contract, supervised restart budgets, busy-slash-command rejection texts, and how authorization is scoped to the live transport profile rather than the routed runtime.

## Facts
- _STUCK_LOOP_FILE = ".restart_failure_counts"
- _AUTO_RESUME_REASONS = frozenset({"restart_timeout", "shutdown_timeout", "restart_interrupted"}) — set by _stop_impl() on force-interrupt or by suspend_recently_active() on crash recovery; means the turn was killed mid-turn, triggering startup auto-resume
- Restart supervision constants: _MAX_SUPERVISED_RESTARTS = 5; _SUPERVISED_HEALTHY_SECS = 300 (ran this long before crashing = healthy, resets counter); _RECONNECT_WATCHER_SLOW_RETRY_SECS = 300; _MAX_SLOW_WATCHER_RESPAWNS = 6 (5-min retries, fail loudly after 30 min of failed respawns while work is queued)
- _TELEGRAM_CAPABILITY_HINT_COOLDOWN_S = 300.0; _APPROVAL_TIMEOUT_SECONDS = 300 (5 minutes); _MAX_INTERRUPT_DEPTH = 3 (caps recursive interrupt handling)
- _BUSY_REJECT_TEXT maps command-specific mid-run rejection messages for busy_policy == "reject": "model", "codex-runtime", "moa"; all others get generic text in _dispatch_busy_slash_command
- _active_profile_name() imports hermes_cli.profiles.get_active_profile_name() and falls back to "default" on exception
- _is_user_authorized_for_source(source, *, allow_adapter_delegation=True) authorizes under the live transport's profile, not the routed runtime, using source._authorization_profile_home with _profile_runtime_scope(Path(...)); passes allow_adapter_delegation keyword only when disabling to preserve the one-argument seam used by plugins/tests
- _cache_session_source(session_key, source) stores dataclasses.replace(source) copies in an OrderedDict self._session_sources with move_to_end LRU eviction, default max size 512 (self._session_sources_max)
- async_session_store property returns a single AsyncSessionStore facade, rebuilt if facade._store is not self.session_store
- Output was truncated; second range continues beyond the shown excerpt

## Concepts
- crash recovery auto-resume
- supervised restart budget
- profile-scoped authorization
- session source LRU cache
- busy slash command rejection
- AsyncSessionStore facade
- gateway runner lifecycle

## Files
- `gateway/run.py`

_Importance: 6 · Confidence: 1_
