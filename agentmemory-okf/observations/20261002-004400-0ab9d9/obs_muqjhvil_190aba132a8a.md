---
type: FileRead
title: Read kanban_db.py exit code and worker context limits
description: Lines 310-334 of 4513 in hermes_cli/kanban_db.py
resource: agentmemory://observation/obs_muqjhvil_190aba132a8a
tags: ["kanban worker context limits", "HERMES_KANBAN_CRASH_GRACE_SECONDS", "HERMES_KANBAN_RATE_LIMIT_COOLDOWN_SECONDS", "BSD EX_CONFIG exit code 78", "relative timestamp formatting", "fileread"]
timestamp: 2026-10-02T05:45:47.468266+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 2
confidence: 1
---
# Summary

A read of kanban_db.py covered lines 310-334 and exposed terminal-provider exit-code handling plus environment-driven crash grace and rate-limit cooldown settings. It also revealed worker context limits and relative-age formatting used to keep task context bounded and readable. The read was truncated, so remaining implementation details lie beyond line 334.

## Facts
- Read returned lines 310-334 from a 4513-line, 196567-byte file; output was truncated and the next offset is 335.
- KANBAN_TERMINAL_PROVIDER_EXIT_CODE is 78, documented as BSD EX_CONFIG; the comment says use the first occurrence instead of spending failure_limit identical spawns.
- _resolve_crash_grace_seconds() reads HERMES_KANBAN_CRASH_GRACE_SECONDS through _env_int and defaults to DEFAULT_CRASH_GRACE_SECONDS; 0 means immediate, for tests.
- _resolve_rate_limit_cooldown_seconds() reads HERMES_KANBAN_RATE_LIMIT_COOLDOWN_SECONDS through _env_int and defaults to DEFAULT_RATE_LIMIT_COOLDOWN_SECONDS; 0 means next tick, for tests.
- Worker context caps are _CTX_MAX_PRIOR_ATTEMPTS = 10, _CTX_MAX_COMMENTS = 30, _CTX_MAX_FIELD_BYTES = 4 * 1024, _CTX_MAX_BODY_BYTES = 8 * 1024, and _CTX_MAX_COMMENT_BYTES = 2 * 1024, sized for a ~100k-char prompt with headroom.
- _relative_age(ts, now=None) returns phrases such as just now, 18h ago, or 3d ago, and an empty string for a missing or invalid timestamp, so LLMs do not treat bare absolute timestamps as current facts.

## Concepts
- kanban worker context limits
- HERMES_KANBAN_CRASH_GRACE_SECONDS
- HERMES_KANBAN_RATE_LIMIT_COOLDOWN_SECONDS
- BSD EX_CONFIG exit code 78
- relative timestamp formatting

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`

_Importance: 2 · Confidence: 1_
