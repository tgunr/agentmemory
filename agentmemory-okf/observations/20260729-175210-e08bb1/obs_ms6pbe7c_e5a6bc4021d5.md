---
type: file_edit
title: Added session profile truncation atom and setter
description: Edited session store to track per-profile truncation state
resource: agentmemory://observation/obs_ms6pbe7c_e5a6bc4021d5
tags: ["session state store", "atom-based state management", "session profile truncation", "TypeScript store edit", "file_edit"]
timestamp: 2026-07-29T23:13:54.596125+00:00
source: agentmemory
session_id: 20260729_175210_e08bb1
importance: 5
confidence: 1
---
# Summary

The session store was edited to add a boolean-map atom for tracking whether session profile data is truncated, along with its setter. The new state and setter were placed around the existing session total and loading state without removing them. This supports downstream logic that needs to know when profile-level session data is incomplete or truncated.

## Facts
- Modified /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session.ts by adding an exported atom named $sessionProfilesTruncated that holds a boolean map keyed by string, placed immediately before $sessionProfileTotals.
- Added a setter named setSessionProfilesTruncated that accepts an Updater for the boolean map and calls updateAtom on $sessionProfilesTruncated, inserted after setSessionProfileTotals.
- Existing $sessionProfileTotals and $sessionsLoading atoms and their setters were left intact.
- The edit script ran successfully, printed Done, returned exit_code 0, and completed in 0.04 seconds.

## Concepts
- session state store
- atom-based state management
- session profile truncation
- TypeScript store edit

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 5 · Confidence: 1_
