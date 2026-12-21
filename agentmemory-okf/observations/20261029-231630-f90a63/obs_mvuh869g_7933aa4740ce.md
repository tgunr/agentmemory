---
type: CommandRun
title: Inspect profiles.list roster session fields in TUI gateway
description: Grep of tui_gateway/methods_profiles.py around profiles.list and session enrichment helpers
resource: agentmemory://observation/obs_mvuh869g_7933aa4740ce
tags: ["TUI gateway", "profile roster", "profiles.list", "SessionDB read-only", "session enrichment", "roster polling cache", "Hermes profiles", "commandrun"]
timestamp: 2026-10-30T04:33:02.641059+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 3
confidence: 1
---
# Summary

The tool inspected TUI gateway profile roster code to understand how session previews are attached. It found read-only database access plus session-field caching used to keep frequent 5s roster polling responsive. The profiles.list handler can optionally include those session fields for clients.

## Facts
- The command searched for profiles.list with 55 lines of context in tui_gateway/methods_profiles.py from ~/.hermes/hermes-agent.
- _latest_profile_session_rows calls db.list_sessions_rich(source=None, limit=20, order_by_last_active=True, compact_rows=True) and splits results into human and worker sessions, skipping denied sources; human rows include id, title, preview, started_at, last_active, message_count, and a live count field, while worker rows include id, source, title, and last_active; it returns (None, None) on exception.
- _profile_session_fields attaches last_session, worker_session, and canonical_session using a read-only SessionDB on profile_path/state.db and closes it best-effort; this avoids a writable SessionDB waiting up to 20s for the write lock and running DDL that stalled a 5s roster poll; missing or unreadable DB yields all None.
- Session fields are cached via cached_session_fields from tui_gateway.profile_roster_cache and reused while the profile session store is unchanged (issue #117257), since the roster re-asks every 5s per connection.
- _profile_ui_meta_fields attaches ui_meta, ui_meta_revisions, and has_avatar from profile.yaml and assets; ui_meta_revisions is always present and precedes ui_meta in key order for wire visibility, and it feature-detects gateway-owned CAS for a new profile.
- The profiles.list handler is decorated with _profile_handler("profiles.list", 5061), defaults include_sessions to true, and uses list_profiles(lazy_skill_count=True); session fields are added so a roster paints previews without N calls, while skill_count is last known and refreshed off-request during 5s polling.
- The captured output was truncated early in the profiles.list handler loop, so the remaining handler body is not shown.

## Concepts
- TUI gateway
- profile roster
- profiles.list
- SessionDB read-only
- session enrichment
- roster polling cache
- Hermes profiles

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_profiles.py`

_Importance: 3 · Confidence: 1_
