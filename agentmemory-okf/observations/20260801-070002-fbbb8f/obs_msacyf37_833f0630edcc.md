---
type: file_write
title: Debugging notes written for session CWD project resolution
description: skill_manage write_file in hermes-sidebar-project-scoping
resource: agentmemory://observation/obs_msacyf37_833f0630edcc
tags: ["session CWD resolution", "project scoping", "workspace session startup", "followCwd", "file_write"]
timestamp: 2026-08-01T12:38:58.465794+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 5
confidence: 1
---
# Summary

A debugging notes file was created documenting the session CWD → project resolution flow in the desktop app. It traces the path from sidebar project selection through store actions, backend RPC, workspace session startup, and cwd-following hooks, highlighting the difference between null-path (project-scope resolution) and explicit-path (followCwd) session creation.

## Facts
- File 'references/debugging-notes.md' written to skill 'hermes-sidebar-project-scoping'
- Full path: /Users/davec/.hermes/profiles/cc/skills/autonomous-ai-agents/hermes-sidebar-project-scoping/references/debugging-notes.md
- Notes document full data flow: sidebar click → onEnterProject → syncProjectCwd → enterProject → setActiveProject → backend projects.set_active
- Key finding: when path is null in startWorkspaceSession, explicitTarget is falsy so followCwd is NOT called; cwd resolves via $projectScope
- When StartWorkButton provides explicit worktree path, followCwd IS called
- Session cwd changes trigger followActiveSessionCwd via gateway-event.ts when session.info arrives for active session with moved cwd

## Concepts
- session CWD resolution
- project scoping
- workspace session startup
- followCwd

## Files
- `/Users/davec/.hermes/profiles/cc/skills/autonomous-ai-agents/hermes-sidebar-project-scoping/references/debugging-notes.md`

_Importance: 5 · Confidence: 1_
