---
type: CommandRun
title: Inspected status-bar profile switcher commit
description: Queried commit 27c02f6326 and grep results in use-statusbar-items.tsx
resource: agentmemory://observation/obs_mvuha2ej_7f28e477e4b7
tags: ["git history inspection", "status bar UI", "profile switcher", "projects store", "project name mapping", "commandrun"]
timestamp: 2026-10-30T04:34:30.951033+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 3
confidence: 1
---
# Summary

The agent checked a specific commit in the hermes-agent repository and searched a desktop status-bar hook for profile and project-related logic. The grep hits identify project-backed status labels and a profile-switcher status item, which are relevant to understanding the status bar behavior.

## Facts
- Commit 27c02f6326 is dated Sun Oct 4 19:31:20 2026 -0700 and subject is "catalog: bump claude-subscription-directsdk to 0.3.2 (72249faa)".
- The inspected file is apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx.
- Line 48 imports $projectTree and projectNameForCwd from '@/store/projects'.
- Line 283 contains a comment referring to backend truth via projects.* and to the status item labeling by project.
- Line 497 comments that when the colored strip is hidden, switching profiles always has a door.
- Line 499 defines an id 'profile-switcher'.
- The command ran with cwd /Users/davec/.hermes/hermes-agent and exited 0.

## Concepts
- git history inspection
- status bar UI
- profile switcher
- projects store
- project name mapping

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 3 · Confidence: 1_
