---
type: Search
title: Search for "project" in ui-tui src found formatting and skills references
description: search_files on /Users/davec/.hermes/hermes-agent/ui-tui/src
resource: agentmemory://observation/obs_mvwckrff_613ae94c7c7c
tags: ["project name formatting", "status bar label", "project-local skills", "search"]
timestamp: 2026-10-31T11:58:24.210840+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 4
confidence: 1
---
# Summary

A file content search for "project" in the Hermes TUI source located project-name shortening and cwd/branch formatting logic used in the status bar, plus references to project-local skills scoped per session. This matters for understanding how project identity is rendered and how skills are associated with sessions.

## Facts
- Pattern "project" matched 20 results across 7 files in the ui-tui source tree
- domain/paths.ts defines shortProject (max 18 chars) and fmtProjectCwdBranch for status-bar labels showing project inline with cwd/branch
- app/useMainApp.ts line 1607 calls fmtProjectCwdBranch with ui.info?.project?.name
- hooks/useCompletion.ts and app/slashCatalog.ts reference project-local skills tied to the session repo

## Concepts
- project name formatting
- status bar label
- project-local skills

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/domain/paths.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/hooks/useCompletion.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/useMainApp.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slashCatalog.ts`

_Importance: 4 · Confidence: 1_
