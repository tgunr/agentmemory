---
type: file_write
title: Created skill reference for moving Hermes sidebar project sessions
description: Wrote hermes-workspace-context guidance on remapping SQLite sessions.cwd for Desktop sidebar projects
resource: agentmemory://observation/obs_mtf7d1tl_d71cccc6510f
tags: ["Hermes sessions", "SQLite sessions.cwd", "Desktop sidebar projects", "SAMBA mount", "rsync pitfalls", "skill reference documentation", "file_write"]
timestamp: 2026-08-30T02:40:56.693204+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 6
confidence: 1
---
# Summary

A skill reference was written to document how to move Desktop sidebar project data by updating the cwd prefix in Hermes state.db instead of moving files. The guidance includes backup, survey, remap, verification, and relaunch steps, plus verified session counts and warnings about SAMBA mount stalls and projects.db red herrings.

## Facts
- Created references/move-sidebar-project-sessions.md in skill hermes-workspace-context at /Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/references/move-sidebar-project-sessions.md.
- Desktop PROJECTS sidebar nodes are auto-derived from the cwd column of sessions rows in ~/.hermes/state.db per profile; a project is usually a distinct/leading cwd prefix, and there is frequently no projects.db row, so grep of projects.db or workspaces.json is a red herring.
- Procedure: back up with cp -p ~/.hermes/state.db /tmp/state.db.bak-$(date +%Y%m%d_%H%M%S); survey with sqlite3 ~/.hermes/state.db "SELECT cwd, COUNT(*) FROM sessions GROUP BY cwd ORDER BY COUNT(*) DESC;"; remap with UPDATE sessions SET cwd = REPLACE(cwd,'/Volumes/davec','/Users/davec') WHERE cwd LIKE '/Volumes/davec%'; verify source count becomes 0 and destination count grows.
- Messages stay linked by session_id, so the operation copies/deletes nothing; do not hand-edit messages_fts because a pure sessions.cwd UPDATE does not touch messages and triggers keep the search index consistent.
- Desktop caches the project tree in memory, so the sidebar will not refresh until the Hermes Desktop app is quit and fully relaunched.
- Verified 2026-08-29 example: the davec sidebar node had 80 sessions under /Volumes/davec (76 at root plus 4 in /Volumes/davec/Work/tiltpal), all default profile; /Volumes/davec is a SAMBA mount of the user's Debian home; destination Home was /Users/davec with 160 sessions.
- After remap there were 0 sessions on the mount, Home had 236 sessions, and 55,010 messages remained intact by session_id; the SAMBA mount was left mounted because the user wanted it.
- Clarify filesystem versus session data first: moving Hermes sessions is a one-row SQL UPDATE, while moving files is heavy and risky; "move everything" may initially be ambiguous and can require clarification that it means Hermes sessions, not cp/rsync.
- Never rsync the whole SAMBA home mount to merge projects: plain ls and rsync --dry-run timed out at 150-180s and the traversal stalls/corrupts or aborts; if real files must move, copy specific named subfolders with rsync -a --ignore-existing and retry past stalls.
- Deleting a project only clears sessions pointing at that cwd and does not unmount the volume; moving folder rows between projects.db files is a different task referenced by references/projects-cross-profile-move.md.

## Concepts
- Hermes sessions
- SQLite sessions.cwd
- Desktop sidebar projects
- SAMBA mount
- rsync pitfalls
- skill reference documentation

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/references/move-sidebar-project-sessions.md`

_Importance: 6 · Confidence: 1_
