---
type: FileRead
title: Read gateway/session_controls.py lines 60-175
description: Inspected session control helpers and found an unresolved git merge conflict
resource: agentmemory://observation/obs_mwgxtqqc_a74580382024
tags: ["git merge conflict", "session profile move", "SQLite transactional adoption", "runtime store error", "fileread"]
timestamp: 2026-11-14T21:48:38.672993+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 7
confidence: 1
---
# Summary

The read exposed an unresolved git merge conflict in gateway/session_controls.py between a HEAD version retaining `display_projection` and an incoming version introducing profile-home resolution and `move_session_rows` for `session.profile.move`. The conflict must be resolved before the file can be used; the incoming side adds profile-move file operations that archive source session rows rather than deleting them.

## Facts
- File /Users/davec/.hermes/hermes-agent/gateway/session_controls.py contains an unresolved merge conflict marker (`<<<<<<< HEAD`) around line ~100
- HEAD side defines `display_projection(history, profile_home, image_urls=True)`
- Other side defines `_profile_home_for(name)` resolving a profile name to its HERMES_HOME via `get_profile_dir`, raising RuntimeStoreError('invalid_params') on failure
- Other side defines `move_session_rows(source_home, target_home, session_key, to_profile)` which adopts one session's compression lineage into target_home's state.db and archives source rows with end_reason='adopted_by_profile'
- `move_session_rows` uses SessionDB from hermes_state and performs synchronous SQLite; refusals are RuntimeStoreErrors, never half-applied states
- Helper `_log_refusal(profile, method, exc)` logs gateway refusals with debug/info/warning levels based on reason and field
- Helper `_log_storage_failure(profile, method, session_id, exc)` deduplicates tracebacks per (method, error class) and caps session_id display at 64 chars
- `_PROFILE_IMPLICIT` frozenset lists verbs whose param sets never carry a profile key (session.create, session.list, session.info, session.resume, session.detach, prompt.submit, prompt.receipt, prompt.cancel, prompt.resolve_unknown, prompt.steer_queued, prompt.replace_queued, session.interrupt, session.events.since, session.mutate, session.stats, approval.respond, clarify.respond)
- `_END_REASON` regex validates short snake_case end_reason labels stored as sessions.end_reason

## Concepts
- git merge conflict
- session profile move
- SQLite transactional adoption
- runtime store error

## Files
- `gateway/session_controls.py`

_Importance: 7 · Confidence: 1_
