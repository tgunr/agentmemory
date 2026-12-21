---
type: Observation
title: Lesson: Hermes project migration means session cwd re-pointing, not filesystem moves
description: Saved memory lesson after clarifying that 'moving/deleting a project' refers to Hermes session data, not files
resource: agentmemory://observation/obs_mtf7c2f0_8d16b6f65d0c
tags: ["Hermes Desktop projects", "session cwd re-pointing", "state.db sessions table", "sidebar auto-derived project nodes", "SAMBA mount pitfall", "rsync stalls/corruption", "observation"]
timestamp: 2026-08-30T02:40:10.811693+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 7
confidence: 1
---
# Summary

A memory lesson was saved recording a common pitfall in Hermes Desktop project management: users asking to move or delete a project usually mean session data, not filesystem contents. The correct approach is to re-point sessions.cwd in state.db, while deleting only clears the auto-derived sidebar node and never unmounts a SAMBA volume. This prevents expensive, risky rsync operations on whole SAMBA mounts.

## Facts
- User request 'move everything from project X into project Y / delete project X' should not trigger filesystem moves; clarify that it likely means Hermes session data.
- For Hermes Desktop sidebar projects, the project node is auto-derived from session cwd; 'moving' a project means re-pointing sessions.cwd in state.db, and messages follow by session_id.
- 'Delete the project' only removes the auto-derived node once no sessions point at that cwd; it does NOT unmount a SAMBA volume.
- Never rsync a whole SAMBA home mount (e.g. /Volumes/davec) for this task, as it stalls or corrupts data.
- Context: the 'davec' project should not access /Volumes/davec, the user's Debian home SAMBA mount; clarified as Hermes session data.
- Lesson id lsn_2238cf8401b7bae3 saved with confidence 0.9, decay rate 0.05, project 'hermes'.

## Concepts
- Hermes Desktop projects
- session cwd re-pointing
- state.db sessions table
- sidebar auto-derived project nodes
- SAMBA mount pitfall
- rsync stalls/corruption

## Files
- `/Volumes/davec`

_Importance: 7 · Confidence: 1_
