---
type: CommandRun
title: ProjectMenu tests cover Reveal disabling and Archive undo
description: Tail of apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx
resource: agentmemory://observation/obs_mxm5d4zk_75787e39b25f
tags: ["React Testing Library", "Vitest mock assertions", "ProjectMenu actions", "archive and undo flow", "auto project discovery", "commandrun"]
timestamp: 2026-12-13T17:58:14.144827+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 2
confidence: 1
---
# Summary

A tail command read the final section of the ProjectMenu test file, confirming the expected disabled Reveal behavior for gateway and browser Webapp local projects. The tests also document the one-click Archive flow with an Undo restore and the omission of Archive for auto-discovered projects.

## Facts
- The terminal command ran cd /Users/davec/.hermes/hermes-agent and tail -60 apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx, exiting 0 with no error.
- The final test section covers ProjectMenu actions for Reveal in file manager, Archive, and auto-project omission.
- The test keeps Reveal disabled for another gateway's project by rendering ProjectMenu with a studio project having connectionId studio and profile research, opening Actions, expecting the Reveal in file manager menuitem to have aria-disabled true, and asserting clicking it does not call revealPath.
- The test keeps Reveal disabled for a Webapp tab's own local project by setting documentElement.dataset.hermesDesktopHost to browser, rendering an auto project with connectionId local, expecting Reveal aria-disabled true, and deleting the dataset in a finally block.
- The archive test expects clicking Archive to call archiveProject with p1, notify once with an action labeled Undo, and Undo onClick to call archiveProject with p1 and true for restore without a second archive.
- The auto project test expects no Archive menuitem for an autoProject; comments explain auto-discovered rows have no projects.db record and are covered by one-way Hide from sidebar with Undo.

## Concepts
- React Testing Library
- Vitest mock assertions
- ProjectMenu actions
- archive and undo flow
- auto project discovery

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx`

_Importance: 2 · Confidence: 1_
