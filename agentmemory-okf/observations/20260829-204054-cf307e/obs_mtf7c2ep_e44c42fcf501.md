---
type: Observation
title: Hermes Desktop sidebar project migration via SQLite cwd remap
description: Sidebar project list is derived from sessions.cwd in ~/.hermes/state.db, not from project or workspace metadata
resource: agentmemory://observation/obs_mtf7c2ep_e44c42fcf501
tags: ["Hermes Desktop", "sidebar projects", "SQLite state.db", "session cwd migration", "observation"]
timestamp: 2026-08-30T02:40:10.799091+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 8
confidence: 1
---
# Summary

The observation records a verified procedure for moving a Hermes Desktop sidebar project's sessions and messages by rewriting session cwd values in state.db. This matters because the sidebar is auto-derived from session cwd, so database remapping is sufficient and file moves are unnecessary.

## Facts
- Hermes Desktop sidebar PROJECTS is auto-derived from the cwd column in ~/.hermes/state.db sessions; it does not come from projects.db rows or webui/workspaces.json.
- A project node appears per distinct or grouped cwd, and moving data means re-pointing session cwd rather than copying files.
- Backup state.db with cp -p ~/.hermes/state.db /tmp/state.db.bak-$(date +%Y%m%d_%H%M%S), then survey sessions grouped by cwd.
- Remap with UPDATE sessions SET cwd = REPLACE(cwd, '/Volumes/davec', '/Users/davec') WHERE cwd LIKE '/Volumes/davec%'; messages remain linked by session_id, so no message copy or delete is needed.
- Verify with SELECT cwd, COUNT(*) FROM sessions WHERE cwd LIKE '/Volumes/davec%'; expected 0, then quit and relaunch Hermes Desktop because it caches the project tree in memory.
- Verified 2026-08-29: the davec node held 80 sessions under /Volumes/davec (76 at root plus 4 in /Volumes/davec/Work/tiltpal), all default profile; after remap to /Users/davec, Home grew from 160 to 236 sessions and 0 remained on the mount.
- The source SAMBA mount was intentionally left mounted.

## Concepts
- Hermes Desktop
- sidebar projects
- SQLite state.db
- session cwd migration

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 8 · Confidence: 1_
