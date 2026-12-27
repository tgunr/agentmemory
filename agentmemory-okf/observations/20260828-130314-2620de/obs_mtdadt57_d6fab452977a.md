---
type: FileRead
title: Viewed projects-use-workflow skill
description: Skill documenting the `use` command in projects.py and its propagation across profile copies
resource: agentmemory://observation/obs_mtdadt57_d6fab452977a
tags: ["projects registry", "session history linking", "cwd propagation", "HERMES_CWD marker", "multi-profile sync", "quick command pitfall", "fileread"]
timestamp: 2026-08-28T18:29:58.600180+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 7
confidence: 1
---
# Summary

The skill_view returned the full projects-use-workflow skill, which documents the `use` command added to projects.py. It covers the command's three effects (registry link, state.db cwd update, CD marker), session id resolution, the runtime marker format consumed by the local terminal backend, and the critical distinction between running through the terminal tool (auto-relocates cwd) versus as a bare quick command (ephemeral subprocess, no persistence). It also notes that all 10 duplicated profile copies must be kept in sync.

## Facts
- Skill name: projects-use-workflow, version 1.0.0, author Hermes Agent (cc profile), license MIT, platforms linux/macos/windows
- Documents the `use` command in ~/.hermes/profiles/<name>/skills/productivity/projects/scripts/projects.py
- Command syntax: /projects use <name> [--session ID] [--note TEXT] [--no-cd]
- Does three things: appends {session_id, linked, note} to project's sessions[] (de-dup by session_id); UPDATE sessions SET cwd = project path WHERE id = sid in state.db; prints CD marker by default
- Desktop sidebar groups a session under a project only when BOTH cwd match AND registry link are true
- Session id resolution order: --session arg > $HERMES_SESSION_ID > $HERMES_SESSION_KEY; errors if none available
- CD marker format: CD: <path> plus __HERMES_CWD_{session_id}__<path>__HERMES_CWD_{session_id}__; parsed by tools/environments/base.py._extract_cwd_from_output
- With --no-cd both markers suppressed (history link only)
- Gotcha A: running use through the terminal tool auto-relocates self.cwd via marker parsing
- Gotcha B: running /pu as bare exec quick command runs in ephemeral subprocess; cd cannot persist and env may lack HERMES_SESSION_ID
- Mandatory follow-up after /pu: issue a real terminal cd to the printed path so live working dir matches
- Must keep all 10 duplicated profile copies in sync when editing projects.py
- Related skill: productivity/projects

## Concepts
- projects registry
- session history linking
- cwd propagation
- HERMES_CWD marker
- multi-profile sync
- quick command pitfall

## Files
- `~/.hermes/profiles/<name>/skills/productivity/projects/scripts/projects.py`

_Importance: 7 · Confidence: 1_
