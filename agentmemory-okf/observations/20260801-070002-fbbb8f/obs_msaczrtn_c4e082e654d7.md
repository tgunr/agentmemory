---
type: Error
title: Failed skill patch: debugging-notes.md not loaded in review turn
description: skill_manage patch for hermes-sidebar-project-scoping blocked pending skill_view
resource: agentmemory://observation/obs_msaczrtn_c4e082e654d7
tags: ["skill management patch workflow", "longest-prefix folder matching", "project scoping", "path canonicalization", "TUI gateway", "error"]
timestamp: 2026-08-01T12:40:01.578437+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 4
confidence: 1
---
# Summary

An attempt to patch debugging-notes.md with updated debugging notes on project-scoping failed at the tool layer due to a read-before-write requirement, not a content error. The patch text captures backend folder-matching logic and an unresolved frontend path-matching question, so it must be reloaded and re-applied after a skill_view call.

## Facts
- skill_manage action=patch for skill 'hermes-sidebar-project-scoping' targeting references/debugging-notes.md was refused because the file content had not been loaded in this review turn; requires skill_view(name, file_path=...) first, then retry the write with just-returned content.
- Patch content documents backend _project_for_path and _FolderIndex.match in tui_gateway/project_tree.py around lines 455-499: _FolderIndex builds _by_path from project folders using _path_key, and match(target) tries the longest segment prefix first to return the owning project plus depth, with None and -1 when no match.
- Backend canonicalizes with _path_key (casefold for Windows); frontend projectIdForCwd uses underPath splitting on [/\\] without casefold, and the exact underPath implementation in workspace-groups.ts still needs verification.
- If underPath works correctly the $projectScope race in followActiveSessionCwd is the primary suspect; if underPath is broken projectIdForCwd returns null for any cwd and the root cause is elsewhere. Recommended fix: compare against $activeProjectId instead of $projectScope.

## Concepts
- skill management patch workflow
- longest-prefix folder matching
- project scoping
- path canonicalization
- TUI gateway

## Files
- `references/debugging-notes.md`
- `tui_gateway/project_tree.py`
- `workspace-groups.ts`

_Importance: 4 · Confidence: 1_
