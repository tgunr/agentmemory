---
type: file_edit
title: Add CROSS_PROFILE_POLL_INTERVAL_MS constant to desktop controller
description: Patched desktop-controller.tsx to add an 8s cross-profile poll cadence with explanatory comment
resource: agentmemory://observation/obs_mrylganr_60614809747f
tags: ["cross-profile session polling", "polling interval constants", "session.info events", "desktop controller / rail UI status", "TypeScript TSX", "file_edit"]
timestamp: 2026-07-24T07:03:35.399011+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 4
confidence: 1
---
# Summary

An edit was applied to the desktop controller source to introduce a dedicated polling interval for cross-profile session monitoring. The change adds the constant plus a comment documenting why non-active profiles need separate polling, since session.info only reaches the active profile's socket. This supports rail UI updates (e.g., the "ai" square) reflecting finished sessions while the user views another profile.

## Facts
- Patch replaced the two existing constants block in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx and inserted a new constant CROSS_PROFILE_POLL_INTERVAL_MS = 8_000 after MESSAGING_POLL_INTERVAL_MS = 10_000 and ACTIVE_MESSAGING_SESSION_POLL_INTERVAL_MS = 5_000
- Comment states the cross-profile pulse monitor detects finished/attention sessions in profiles other than the active one, because the gateway only delivers session.info for the active profile's socket
- Comment gives example: a finished session in profile "ai" lights up the "ai" square in the rail even while the user is looking at "default"
- Patch succeeded with success: true; lint status skipped because no linter exists for .tsx files
- Warning: file was previously read with offset/limit pagination (partial view), so it should be re-read in full before any overwrite

## Concepts
- cross-profile session polling
- polling interval constants
- session.info events
- desktop controller / rail UI status
- TypeScript TSX

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx`

_Importance: 4 · Confidence: 1_
