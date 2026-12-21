---
type: CommandRun
title: Compared HEAD vs origin/main session and project store exports
description: Ran git show queries on hermes-agent desktop app store files
resource: agentmemory://observation/obs_mtk3dddx_47e1bd1e102a
tags: ["git branch comparison", "Zustand atoms", "session state management", "normalizeProfileKey", "commandrun"]
timestamp: 2026-09-02T12:48:04.097465+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 5
confidence: 1
---
# Summary

The agent ran a terminal command to inspect differences between HEAD and origin/main branches in the Hermes agent repository. It confirmed that HEAD's session store exports remembered session ID helpers and session/cron/messaging atom state, while origin/main's projects store exports a $projectTree atom. The session action utils reference profile normalization and remembered session profile logic, indicating profile-scoped session handling.

## Facts
- HEAD: apps/desktop/src/store/session.ts exports getRememberedSessionId at line 94 and setRememberedSessionId at line 100
- HEAD: same file exports $sessions, $cronSessions, $messagingSessions atoms at lines 631, 635, 646
- origin/main: apps/desktop/src/store/projects.ts exports $projectTree atom at line 47
- HEAD: apps/desktop/src/app/session/hooks/use-session-actions/utils.ts imports normalizeProfileKey from '@/store/profile' at line 9 and references rememberedSessionProfile at line 14
- utils.ts uses normalizeProfileKey on lines 791, 871, 891, 895 and rememberedSessionProfile at line 925

## Concepts
- git branch comparison
- Zustand atoms
- session state management
- normalizeProfileKey

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`

_Importance: 5 · Confidence: 1_
