---
type: file_write
title: Desktop workspace/project/cwd sync diagnosis
description: Documentation of terminal and project scope divergence in Hermes desktop app
resource: agentmemory://observation/obs_msaj4zbu_a2fd1de4a66e
tags: ["cwd synchronization", "project scope vs session cwd", "PTY terminal behavior", "bang-shell commands", "Electron desktop app architecture", "file_write"]
timestamp: 2026-08-01T15:32:02.390152+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 6
confidence: 1
---
# Summary

Created a diagnostic reference file explaining the mismatch between project selection, agent terminal state, and UI status bar labels in the Hermes Electron desktop application. This clarifies why the status bar might show a different project name and why bang-shell commands are unavailable in the desktop composer.

## Facts
- Three separate CWD concepts exist: Selected project scope, Agent/session cwd, and Terminal pane cwd (xterm.js PTY).
- Status bar label is derived from the project that owns the current CWD path, not necessarily the selected project.
- The '!' bang-shell command is disabled in the desktop app because HERMES_SESSION_PLATFORM is set.
- Terminal pane processes do not automatically follow agent 'cd' commands after tab creation.

## Concepts
- cwd synchronization
- project scope vs session cwd
- PTY terminal behavior
- bang-shell commands
- Electron desktop app architecture

## Files
- `/Users/davec/.hermes/profiles/ai/skills/debugging/hermes-profile-debugging/references/desktop-workspace-sync.md`

_Importance: 6 · Confidence: 1_
