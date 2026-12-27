---
type: FileRead
title: Read session context rail status-bar component
description: Inspected session-context-rail.tsx to understand gateway/profile/project readouts and fallback logic.
resource: agentmemory://observation/obs_muo88pin_46892f05d29b
tags: ["TypeScript React component", "session context rail", "status bar", "i18n", "store hooks", "placeholder fallback", "profile display names", "project scopes", "fileread"]
timestamp: 2026-09-30T14:55:11.660513+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

The file implements the status-bar session context rail by formatting three context values with deliberate degradation for missing, loading, all-profiles, and local-only cases. The component combines multiple store-backed selectors with local UI state, making the helper logic important for understanding display behavior and testability without rendering.

## Facts
- Read /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.tsx from line 85 with limit 140; output was truncated before the full component.
- Defines SessionContextField with placeholder, kind, role, and value fields; role is human-readable Gateway, Profile, or Project and kind is a stable discriminator not to be string-matched for logic.
- Defines SessionContextFieldInput with allProfiles, context, and nullable profileDisplayName, plus SessionContextFieldCopy with keys allProfiles, allProjects, gateway, loading, profile, project, and thisDevice.
- Exports pure sessionContextFields producing three readouts in bar order for gateway, profile, and project, with explicit placeholder handling.
- Gateway fallback uses gateway.label or copy.thisDevice when gateway.mode is local, otherwise null placeholder; project fallback uses copy.allProjects for unscoped or all-projects scope, but null for a scoped unlabeled project; profile never placeholders and uses allProfiles copy or profileDisplayName or raw profile.
- SessionContextRail uses useI18n and many useStore hooks for session context, show-all-profiles, active gateway profile, profiles, profile colors/order, connections registry, active/pending connection ids, project tree, and project scope; it also holds local open and query state and uses useMemo with normalizeProfileKey to find the active profile.

## Concepts
- TypeScript React component
- session context rail
- status bar
- i18n
- store hooks
- placeholder fallback
- profile display names
- project scopes

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.tsx`

_Importance: 3 · Confidence: 1_
