---
type: discovery
title: Session search: nested project switch/restart/rebuild context
description: Found prior local session about nested projects and merge_project cherry-picks
resource: agentmemory://observation/obs_mwxjulbq_c004a9b4d02f
tags: ["nested projects", "parent_id", "gateway API validation", "project hierarchy", "desktop sidebar", "CLI project parent selection", "git cherry-pick", "git worktree", "discovery"]
timestamp: 2026-11-26T12:49:28.694762+00:00
source: agentmemory
session_id: local-fd7ec92a198fbcf1addee07ed1758832fd940d6bd8b710c47adeeabca8469491
importance: 7
confidence: 1
---
# Summary

A session_search for "switch restart rebuild" surfaced a prior local session about nested projects on branch projects/nesting. It documented gateway, store, and desktop limitations with parent_id plus a cherry-pick onto merge_project and a picker test for parent/child ordering. This context is useful for continuing hierarchy work or rebuilding and switching branches.

## Facts
- session_search query "switch restart rebuild" returned one local session dated November 25, 2026 at 01:39 PM, title "Create nested project Equipment/xtool", model anthropic/claude-opus-5.5.
- The session reports nested projects working end to end on new branch projects/nesting based on main, adding one commit d32cea51ac; main is untouched and the work was not run in the live app or merged into main.
- Earlier blockers: gateway rejected parent_id on projects.create/projects.update with error 4000 because message definitions omitted it; project store saved parent_id but no path set it; desktop data excluded parent_id; CLI and desktop could not choose a parent.
- Changes included accepting parent_id on gateway create/update and returning it on project and sidebar entries; project store handling for a parent given by slug, though the response was truncated.
- A cherry-pick onto merge_project used worktree /Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project and came from commit a29d76292143ab6ac6c064050e90ea0c1fd129ad; it added depth-first statusbar project tree ordering with indentation and a picker test for parent/child ordering, fixing lint in added lines.
- User messages referenced session local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d and merging projects/hierarchy into merge_project; scratch worktree /Users/davec/.hermes/cache/scratch/hier-verify was removed.

## Concepts
- nested projects
- parent_id
- gateway API validation
- project hierarchy
- desktop sidebar
- CLI project parent selection
- git cherry-pick
- git worktree
- merge_project branch
- projects/nesting branch

## Files
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project`
- `/Users/davec/.hermes/cache/scratch/hier-verify`

_Importance: 7 · Confidence: 1_
