---
type: file_edit
title: Update projects skill use command with --no-cd
description: Documented behavior change in the productivity projects skill
resource: agentmemory://observation/obs_mtd8rmti_a1f968578606
tags: ["CLI documentation", "session-project association", "state.db cwd tracking", "working directory switching", "Hermes skills", "file_edit"]
timestamp: 2026-08-28T17:44:44.356530+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 4
confidence: 1
---
# Summary

The patch updated the projects skill documentation for the `use` command, adding `--no-cd` and the default `CD: <path>` output behavior. It documents that `use` both associates the session with a project and moves its recorded cwd in `state.db`, while `--no-cd` restricts it to history linking. This is a documentation-only change to a Markdown skill file.

## Facts
- Edited /Users/davec/.hermes/profiles/cc/skills/productivity/projects/SKILL.md to update the `use` command documentation row.
- New usage is `use <name> [--session ID] [--note TEXT] [--no-cd]`.
- `use` sets the project the current session is in for session history by linking the session to the project and pointing its `cwd` in `state.db` at the project path so it nests in the Desktop sidebar.
- Session id auto-reads `$HERMES_SESSION_ID` or can be passed with `--session`; the operation is de-dup safe.
- By default `use` prints a `CD: <path>` marker that the agent uses to relocate its working dir; `--no-cd` limits the action to history linking only.
- Patch succeeded; lint was skipped because .md files have no linter.

## Concepts
- CLI documentation
- session-project association
- state.db cwd tracking
- working directory switching
- Hermes skills

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/SKILL.md`

_Importance: 4 · Confidence: 1_
