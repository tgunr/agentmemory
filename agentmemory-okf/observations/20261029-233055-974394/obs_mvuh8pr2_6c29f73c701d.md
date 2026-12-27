---
type: FileRead
title: Read test file for B11 legacy fallback profile scope
description: tests/tui_gateway/test_legacy_fallback_profile_scope.py
resource: agentmemory://observation/obs_mvuh8pr2_6c29f73c701d
tags: ["profile scoping", "legacy session fallback", "SessionDB per profile home", "fileread"]
timestamp: 2026-10-30T04:33:27.898664+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

Read the first 80 lines of the B11 regression test. It validates that legacy session fallback (session.most_recent, session.active_list) respects the actor's profile_id, so a secondary profile ticket no longer leaks the launch profile's latest session id/title or other profiles' live rows.

## Facts
- Test verifies a profile-bound ticket reads only its own profile's sessions via legacy fallback
- Uses SessionDB per profile home: launch/state.db and bee/state.db under tmp_path
- Tests methods session.most_recent and session.active_list through dispatch_legacy
- Bee profile ticket returns bee-sid/BEE_TITLE and only live-bee session
- Launch profile ticket returns launch-sid and both live-launch and live-bee sessions
- Live sessions carry profile_home attribute to scope results
- Imports legacy_fallback_allowed and dispatch_legacy from tui_gateway.ws_legacy_fallback

## Concepts
- profile scoping
- legacy session fallback
- SessionDB per profile home

## Files
- `tests/tui_gateway/test_legacy_fallback_profile_scope.py`

_Importance: 5 · Confidence: 1_
