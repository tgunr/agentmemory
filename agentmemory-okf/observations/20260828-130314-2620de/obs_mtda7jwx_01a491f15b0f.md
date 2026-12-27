---
type: FileRead
title: Read projects-use-workflow SKILL.md documentation
description: Skill documenting the `use` command in projects.py registry manager
resource: agentmemory://observation/obs_mtda7jwx_01a491f15b0f
tags: ["projects-use-workflow", "projects.py registry manager", "session history linkage", "cwd propagation", "CD marker protocol", "multi-profile sync", "subprocess cd limitation", "fileread"]
timestamp: 2026-08-28T18:25:06.701913+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

The SKILL.md file documents the `use` command design for the projects registry manager. It captures the registry link + state.db cwd update pairing, CD marker protocol for agent-side cd, session id resolution order, and the subprocess cd limitation gotcha. Used when adding subcommands, propagating across 10 profile copies, or diagnosing sidebar/session linkage issues.

## Facts
- File: /Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md
- Skill: projects-use-workflow v1.0.0, author Hermes Agent (cc profile), MIT license
- Documents the `use` command in projects.py located at ~/.hermes/profiles/<name>/skills/productivity/projects/scripts/projects.py
- 10 duplicated copies of projects.py must stay in sync across profiles
- Command syntax: /projects use <name> [--session ID] [--note TEXT] [--no-cd]
- Registry link: appends {session_id, linked, note} to project's sessions[] (de-dup by session_id)
- state.db cwd update: UPDATE sessions SET cwd = <project path> WHERE id = <sid>
- Desktop sidebar groups session under project only when BOTH cwd match AND registry link are true
- CD marker: prints `CD: <path>` by default so calling agent can cd; --no-cd suppresses it
- Session id resolution order: --session arg > $HERMES_SESSION_ID > $HERMES_SESSION_KEY; errors if none available
- Critical gotcha: subprocess cannot cd the agent shell; agent must parse CD: marker and cd itself
- /pu quick command uses --no-cd because quick commands run in ephemeral shell, cd won't persist
- Tags: projects, session-history, cwd, propagation, registry

## Concepts
- projects-use-workflow
- projects.py registry manager
- session history linkage
- cwd propagation
- CD marker protocol
- multi-profile sync
- subprocess cd limitation

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md`

_Importance: 5 · Confidence: 1_
