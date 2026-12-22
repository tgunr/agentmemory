---
type: CommandRun
title: Located listSidebarSessions and recentsProfile usage
description: Grep in desktop frontend source found client hook and backend session API references
resource: agentmemory://observation/obs_mvwrjgi4_1898b4bdbad6
tags: ["listSidebarSessions", "recentsProfile", "sidebar sessions API", "listAllProfileSessions", "TypeScript React hooks", "session profile filtering", "commandrun"]
timestamp: 2026-10-31T18:57:17.642500+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 4
confidence: 1
---
# Summary

A repository search mapped the client and server usage of sidebar session listing and profile filtering. The results show the frontend passes the current session profile into listSidebarSessions, while the backend routes through a legacy implementation that queries recent, cron, and messaging sessions with that profile.

## Facts
- Used execute_code with hermes_tools.terminal to run a grep in ~/.hermes/hermes-agent/apps/desktop/src for listSidebarSessions and recentsProfile in .ts/.tsx files, excluding tests and limiting to first 20 matches.
- app/session/hooks/use-session-list-actions.ts imports getApiRequestConnection, listAllProfileSessions, listSidebarSessions, and type SessionInfo from @/hermes.
- The hook calls listSidebarSessions at line 373 with recentsProfile: sessionProfile.
- api/sessions.ts defines recentsProfile as 'all' or a string at line 225.
- api/sessions.ts has listSidebarSessionsLegacy at line 255; it calls listAllProfileSessions for recent, cron, and messaging sessions with the recentsProfile filter at lines 257-261.
- Exported listSidebarSessions at line 312 falls back to listSidebarSessionsLegacy at lines 314 and 350, and sends recents_profile at line 318.

## Concepts
- listSidebarSessions
- recentsProfile
- sidebar sessions API
- listAllProfileSessions
- TypeScript React hooks
- session profile filtering

## Files
- `./app/session/hooks/use-session-list-actions.ts`
- `./api/sessions.ts`

_Importance: 4 · Confidence: 1_
