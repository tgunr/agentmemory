---
type: FileRead
title: Read session store atoms for attention and finished session IDs
description: Lines 488-517 of desktop session store: $attentionSessionIds and $finishedSessionIds state
resource: agentmemory://observation/obs_mrylf4yf_c9f87a89f7f6
tags: ["nanostores atoms", "reactive session state", "attention indicator", "finished-session pulse", "sidebar UI state", "profile rail", "toggleMembership helper", "fileread"]
timestamp: 2026-07-24T07:02:41.361109+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 4
confidence: 1
---
# Summary

Read of session.ts lines 488-517 documents two reactivity atoms in the desktop store: $attentionSessionIds (blocking user-input prompts, shown persistently in the sidebar) and $finishedSessionIds (turn-complete pulses on the profile rail, cleared when the session is opened). The comments establish an intentional state-separation pattern so needs-input and agent-done get distinct UI treatments.

## Facts
- $attentionSessionIds is a string[] atom separate from $workingSessionIds; a session can be both "working" and need input
- setAttentionSessionIds wraps updateAtom; setSessionAttention(sessionId, needsInput) uses toggleMembership to add/remove IDs
- Sidebar row reads $attentionSessionIds for a persistent indicator that survives window blur / alt-tab (unlike a toast)
- $finishedSessionIds tracks sessions that went working to idle; profile rail uses it to pulse a "your agent is done" indicator
- Attention vs finished are kept distinct so the two states get different visuals instead of one overloaded dot
- Finished entries persist until the user opens the session or switches to its profile, matching the sidebar "glance" model
- $activeSessionId.subscribe clears the finished marker when the user opens the session; returns early if activeId is falsy
- ProfileRail already hides the pulse while the session is active viewing
- File has 597 total lines, 26857 bytes; output truncated at line 517

## Concepts
- nanostores atoms
- reactive session state
- attention indicator
- finished-session pulse
- sidebar UI state
- profile rail
- toggleMembership helper

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 4 · Confidence: 1_
