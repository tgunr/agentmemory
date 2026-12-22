---
type: decision
title: User chose scope for messy repo cleanup
description: Post-tool clarify response after build succeeded
resource: agentmemory://observation/obs_mw9prhli_103509071ff9
tags: ["Git repository cleanup", ".gitignore", "submodules", "sidecar files", "generated files", "decision"]
timestamp: 2026-11-09T20:28:33.361471+00:00
source: agentmemory
session_id: local-e9faad17b851415562080c7ac786bbf23870d766696441da958c3ce6b4883667
importance: 5
confidence: 1
---
# Summary

The agent asked the user how aggressively to clean up a messy but building repository. The user chose the conservative option: update .gitignore, commit the QuickLook/ directory restructure and install.sh fix, but leave duplicate sidecar files and generated dxf-out/ files on disk without deletion or history changes.

## Facts
- Build succeeded (BUILD SUCCEEDED) despite messy repo state
- Mess includes: sources moved into QuickLook/ unstaged, ~80 duplicate sidecar files ('x 2.xmp' / '.imgtagplus 2.json'), 13k generated files in dxf-out/, 2 submodules ahead of their pointers
- Four cleanup options were offered to the user
- User selected: Fix .gitignore + commit the QuickLook/ restructure and install.sh fix, leave junk files on disk untouched
- Clarify status: answered, outcome: submitted

## Concepts
- Git repository cleanup
- .gitignore
- submodules
- sidecar files
- generated files

## Files
- `.gitignore`
- `QuickLook/`
- `install.sh`
- `dxf-out/`

_Importance: 5 · Confidence: 1_
