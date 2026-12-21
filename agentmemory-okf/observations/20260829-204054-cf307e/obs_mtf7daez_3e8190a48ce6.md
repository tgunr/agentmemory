---
type: Observation
title: Added sidebar project session migration reference
description: Patched SKILL.md in hermes-workspace-context skill
resource: agentmemory://observation/obs_mtf7daez_3e8190a48ce6
tags: ["hermes-workspace-context", "sidebar project migration", "state.db sessions.cwd", "projects.db", "SAMBA stall", "rsync mount", "skill documentation patch", "observation"]
timestamp: 2026-08-30T02:41:07.831203+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 5
confidence: 1
---
# Summary

A skill_manage patch added a new bullet to hermes-workspace-context's SKILL.md for moving a sidebar PROJECT node's session data within one profile. It clarifies that the node comes from sessions.cwd in state.db, not projects.db, and warns that "move project" can mean session remapping rather than rsync of a SAMBA mount; a verified 2026-08-29 example is included.

## Facts
- skill_manage action patch on skill hermes-workspace-context returned success with 1 replacement.
- The patch added a bullet for references/move-sidebar-project-sessions.md.
- The new bullet describes moving a sidebar PROJECT node's session data within one profile.
- The sidebar PROJECT node is auto-derived from sessions.cwd in state.db, not projects.db.
- Migration involves remapping the cwd prefix to "merge into Home" or deleting the node.
- It includes the SAMBA-stall pitfall: "move project" means sessions, not rsync of a mount.
- It includes a verified 2026-08-29 worked example.

## Concepts
- hermes-workspace-context
- sidebar project migration
- state.db sessions.cwd
- projects.db
- SAMBA stall
- rsync mount
- skill documentation patch

## Files
- `references/move-sidebar-project-sessions.md`

_Importance: 5 · Confidence: 1_
