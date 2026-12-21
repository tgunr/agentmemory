---
type: file_edit
title: Add sidebar PROJECT session-move guidance to hermes-workspace-context skill
description: Patched SKILL.md to document re-pointing sessions cwd instead of moving files
resource: agentmemory://observation/obs_mtf7d6sn_3ea38dc8af93
tags: ["Hermes Desktop sidebar PROJECT", "sessions.cwd", "sqlite3 session update", "SAMBA mount stall", "skill SKILL.md patch", "file_edit"]
timestamp: 2026-08-30T02:41:03.140509+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 5
confidence: 1
---
# Summary

A skill patch appended a new section explaining that moving or deleting a Desktop PROJECTS sidebar entry usually means re-pointing sessions.cwd in ~/.hermes/state.db rather than copying files. The documentation includes a sqlite3-based remap procedure and warns that rsync on a SAMBA home mount stalls or corrupts. This matters because the correct action is session-data relocation, not a filesystem copy.

## Facts
- skill_manage patch succeeded on skill 'hermes-workspace-context', updating SKILL.md with 1 replacement and returning success true.
- Added a section titled "Moving a sidebar PROJECT within one profile (session data, not files)".
- Desktop PROJECTS sidebar nodes are auto-derived from the cwd column of sessions rows in ~/.hermes/state.db and usually have no projects.db row behind them.
- "Move project X into Home" or "delete X" means re-pointing those sessions' cwd; messages follow by session_id, with nothing copied or deleted.
- Quick procedure: back up with cp -p ~/.hermes/state.db /tmp/state.db.bak-$(date +%Y%m%d_%H%M%S), survey with sqlite3 SELECT cwd, COUNT(*) FROM sessions GROUP BY cwd ORDER BY COUNT(*) DESC, remap with sqlite3 UPDATE sessions SET cwd = REPLACE(cwd,'/Volumes/davec','/Users/davec') WHERE cwd LIKE '/Volumes/davec%', verify 0 remain on source, then quit and relaunch Desktop because the sidebar tree is cached in memory.
- Do not rsync a SAMBA home mount: ls and rsync --dry-run both timed out at 150-180s, causing stalls or corruption.
- Deleting a project leaves the SAMBA mount mounted and only clears the session grouping.
- Full verified procedure and the SAMBA-stall pitfall are documented in references/move-sidebar-project-sessions.md.

## Concepts
- Hermes Desktop sidebar PROJECT
- sessions.cwd
- sqlite3 session update
- SAMBA mount stall
- skill SKILL.md patch

## Files
- `~/.hermes/state.db`
- `references/move-sidebar-project-sessions.md`

_Importance: 5 · Confidence: 1_
