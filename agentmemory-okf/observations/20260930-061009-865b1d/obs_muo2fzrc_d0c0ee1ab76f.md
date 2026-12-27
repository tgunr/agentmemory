---
type: CommandRun
title: Inspected Vitest config and project navigation helpers
description: Grep command checked test environment/include settings, goToProject behavior, and the NO_PROJECT_ID constant.
resource: agentmemory://observation/obs_muo2fzrc_d0c0ee1ab76f
tags: ["Vitest configuration", "jsdom vs node test environments", "project navigation", "NO_PROJECT_ID sentinel", "sidebar grouping", "commandrun"]
timestamp: 2026-09-30T12:12:53.828389+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

A terminal grep inspected Vitest configuration and project-related source to clarify test environments, file include patterns, project navigation behavior, and the Home bucket sentinel. The config separates jsdom for src tests from node for electron, scripts, and e2e tests, while goToProject enters a project and can optionally create a new session. The workspace groups module defines NO_PROJECT_ID as '__no_project__' and notes it must match the backend tree's NO_PROJECT_ID.

## Facts
- vitest.config.ts line 8 sets environment: 'jsdom'; line 10 sets css.include to [/status-stack\.css$/]; line 12 sets include to ['src/**/*.test.{ts,tsx}'].
- vitest.config.ts line 27 sets environment: 'node'; line 31 sets include to ['electron/**/*.test.ts', 'scripts/**.test.{ts,mjs}', 'e2e/**/*.unit.test.ts'].
- src/store/projects.ts line 121 exports goToProject(id: string, options?: { newSession?: boolean }): void; it calls setSidebarAgentsGrouped(true), calls enterProject(id), and returns early when options?.newSession is falsy.
- src/app/chat/sidebar/projects/workspace-groups.ts line 162 comments that the Home bucket ID must match the backend tree's NO_PROJECT_ID; line 163 exports const NO_PROJECT_ID = '__no_project__'.
- The grep command exited with code 0 and produced no errors.

## Concepts
- Vitest configuration
- jsdom vs node test environments
- project navigation
- NO_PROJECT_ID sentinel
- sidebar grouping

## Files
- `~/.hermes/hermes-agent/apps/desktop/vitest.config.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`

_Importance: 3 · Confidence: 1_
