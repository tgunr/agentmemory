---
type: CommandRun
title: Inspected project navigation and connection typing
description: Grep in desktop app for goToProject, ProjectInfo, and connectionId
resource: agentmemory://observation/obs_muo1i0w1_ea641d43eddd
tags: ["TypeScript", "project navigation", "session startup", "ProjectInfo type", "connectionId backend resolution", "commandrun"]
timestamp: 2026-09-30T11:46:28.990724+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

The agent inspected desktop app code to understand project navigation and backend connection typing. The results define goToProject behavior for starting a new session and clarify ProjectInfo and connectionId usage.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop and searched src/store/projects.ts, src/types/hermes.ts, and src/global.d.ts.
- src/store/projects.ts line 121 exports goToProject(id: string, options?: { newSession?: boolean }): void.
- goToProject sets sidebar agents grouped true, calls enterProject(id), and returns early when options?.newSession is false or omitted.
- With newSession enabled, it computes cwd from projectRootCwd on the project node matching id, then calls requestStartWorkSession(cwd, undefined, { openTab: true }) or requestFreshSession when cwd is unavailable.
- Comments state a new chat cwd priority is explicit sidebar project scope first, then configured default project dir, detached in both local and remote mode; a bare new chat never inherits sticky remembered cwd, citing #57911 and #84220.
- src/types/hermes.ts line 1143 defines ProjectInfo with id, slug, name, description, icon, color, board_slug, primary_path, archived, and created_at; optional/nullable string fields are description, icon, color, board_slug, and primary_path, archived is boolean, created_at is number.
- src/global.d.ts lines 36-82 show connectionId as optional null or string for registry-scoped backend dial by connectionId and profile; an empty or local connectionId delegates to the legacy getConnection path.

## Concepts
- TypeScript
- project navigation
- session startup
- ProjectInfo type
- connectionId backend resolution

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/types/hermes.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/global.d.ts`

_Importance: 4 · Confidence: 1_
