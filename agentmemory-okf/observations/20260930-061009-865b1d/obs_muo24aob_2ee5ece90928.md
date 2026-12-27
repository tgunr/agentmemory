---
type: CommandRun
title: Inspected project scope, active project, NO_PROJECT_ID, and profile switching code
description: Hermes desktop app store and sidebar files
resource: agentmemory://observation/obs_muo24aob_2ee5ece90928
tags: ["project scope", "active project", "profile switching", "persistent atom", "stale-fetch invalidation", "gateway routing", "commandrun"]
timestamp: 2026-09-30T12:03:48.103841+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Inspected four source locations to understand how project scope, active project pointer, NO_PROJECT_ID sentinel, and profile switching interact. Project scope is view state in localStorage separate from the durable active-project pointer in projects.db, while profile switching drives gateway backend reconnection and includes epoch-based invalidation to guard against stale fetches during backend switches.

## Facts
- $projectScope is a persistentAtom stored under key 'hermes.desktop.projectScope', defaulting to ALL_PROJECTS = '__all_projects__'
- exitProjectScope() resets project scope to ALL_PROJECTS
- setActiveProject(id) calls gateway 'projects.set_active' and updates $activeProjectId
- NO_PROJECT_ID = '__no_project__' defined in src/app/chat/sidebar/projects/workspace-groups.ts line 163
- setActiveProfile(name) sets $activeProfile to name or 'default'
- switchProfile(name) calls setActiveProfile then window.hermesDesktop.profile.set(name)
- profileListEpoch mechanism prevents stale backend responses from clobbering $profiles (issue #85731)
- Gateway swap-minimal routing lazily reconnects single gateway to profile's backend on demand

## Concepts
- project scope
- active project
- profile switching
- persistent atom
- stale-fetch invalidation
- gateway routing

## Files
- `src/store/project-scope.ts`
- `src/store/projects.ts`
- `src/app/chat/sidebar/projects/workspace-groups.ts`
- `src/store/profile.ts`

_Importance: 5 · Confidence: 1_
