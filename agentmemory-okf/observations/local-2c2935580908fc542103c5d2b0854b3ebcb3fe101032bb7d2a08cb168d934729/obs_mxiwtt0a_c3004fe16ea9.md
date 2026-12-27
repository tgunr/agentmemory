---
type: CommandRun
title: Inspected MoveToProject and PortalMoveToProject in session actions menu
description: Terminal grep and sed view of apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx
resource: agentmemory://observation/obs_mxiwtt0a_c3004fe16ea9
tags: ["session actions menu", "React store subscriptions", "portal projects", "session project membership", "optimistic session state", "backend support detection", "commandrun"]
timestamp: 2026-12-11T11:35:56.698914+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

A terminal inspection located two sidebar menu helpers in the session actions menu component. The viewed code shows how portal sessions are resolved and enriched with project membership, backend support, optimistic state, and probe details. This context is useful for understanding the project-move/portal session flow without modifying code.

## Facts
- MoveToProjectItems starts at line 269 in apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx.
- PortalMoveToProjectItems starts at line 311 in the same file.
- The sed range 320,345 shows PortalMoveToProjectItems reading stores: $portalAgentProjects, $portalProjectBackendSupport, $portalOptimisticSessionProject, $sessions, $portalProjectSessions, and $portalCarriedSessions.
- Owner is derived from ownerRoute connectionId or null, with targetProfile/profile/profile/default fallback logic.
- Session lookup uses portalSessionRowFor with liveRows, hydratedRows, owner, sessionId, carried rows via visiblePortalCarriedRows, and unrouted set to !ownerRoute.
- Later logic computes agentLabel from owner.profile, entry via agentPortalProjectsFor(allProjects, owner), backendSupportsProjectId via ownerSupportsProjectMembership, optimistic via optimisticMap and portalOptimisticKey, and sessionProbe.cwd from session?.cwd.
- The command completed with exit code 0 and no error.

## Concepts
- session actions menu
- React store subscriptions
- portal projects
- session project membership
- optimistic session state
- backend support detection

## Files
- `apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx`

_Importance: 3 · Confidence: 1_
