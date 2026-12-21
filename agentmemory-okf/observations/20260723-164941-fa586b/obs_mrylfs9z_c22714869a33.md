---
type: file_edit
title: Add per-platform pagination and cross-profile pulse polling to session hooks
description: Patch to use-session-list-actions.ts adding loadMoreMessagingForPlatform and refreshCrossProfilePulse
resource: agentmemory://observation/obs_mrylfs9z_c22714869a33
tags: ["React useCallback memoization", "cross-profile session polling", "per-platform pagination", "session state tracking (finished/attention)", "listAllProfileSessions API", "ProfileRail pulsing", "file_edit"]
timestamp: 2026-07-24T07:03:11.542396+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 7
confidence: 1
---
# Summary

A patch extended use-session-list-actions.ts with two new useCallback helpers: one for independent per-platform messaging pagination and one polling loop that detects finished/attention sessions in other profiles to pulse the ProfileRail squares. The cross-profile poll is needed because the gateway only streams session info for the active profile, so backgrounded sessions would otherwise go unacknowledged. The design relies on bounded pages, a 60-second recent-finish window, and existing setSessionFinished/setSessionAttention state sets.

## Facts
- Patch replaces a file section in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-list-actions.ts, inserting ~80 lines at line ~144.
- Adds loadMoreMessagingForPlatform(platform): filters current $messagingSessions by normalizeSessionSource(s.source) === platform, loads loaded + SIDEBAR_SESSIONS_PAGE_SIZE via listAllProfileSessions(..., 'exclude', 'recent', 'all', { source: platform }), merges incoming via mergeSessionPage(prev.filter(inPlatform), incoming, sessionsToKeep()), and stores Math.max(result.total ?? incoming.length, incoming.length) in setMessagingPlatformTotals per platform.
- Adds refreshCrossProfilePulse: fetches listAllProfileSessions(20, 1, 'exclude', 'recent', 'all') (profile=all), skips sessions whose normalizeProfileKey(session.profile) equals normalizeProfileKey($activeProfile.get()), and uses ended_at != null + !is_active + within RECENT_FINISH_WINDOW_S (60s) to detect just-finished sessions (setSessionFinished(id,true), clears after window).
- Detects attention via handoff_state === 'pending' || 'in_progress' using $attentionSessionIds and setSessionAttention(id, bool), diffing against existing sets to avoid redundant writes.
- Comment states cross-profile monitor runs every CROSS_PROFILE_POLL_MS and only when document is visible, mirroring messaging/cron poll pattern; failures are non-fatal (try/catch, last-known state preserved).
- Motivation: gateway only delivers session.info for the active profile socket, so backgrounded sessions finishing have no way to pulse ProfileRail squares without this poll.

## Concepts
- React useCallback memoization
- cross-profile session polling
- per-platform pagination
- session state tracking (finished/attention)
- listAllProfileSessions API
- ProfileRail pulsing

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-list-actions.ts`

_Importance: 7 · Confidence: 1_
