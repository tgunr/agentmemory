---
type: FileRead
title: Task spec: project popup and switching flow
description: Read task body from temporary file
resource: agentmemory://observation/obs_muo1l9st_9e6e379c4edc
tags: ["project switching", "popup component", "session integration", "accessibility", "fileread"]
timestamp: 2026-09-30T11:49:00.496865+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Read a task specification describing a project popup and switching flow feature. The spec defines UI behavior, state handling, accessibility, and acceptance criteria built on prior session/project integration work.

## Facts
- Task builds on session/project integration from task 0
- Requires a project control opening a popup listing projects for the active profile
- Supports selecting a different project, immediately updating active session project
- Must refresh bottom-rail project context and other project-dependent views
- Must handle loading, empty, unavailable, and failure states
- Must prevent duplicate submissions and close popup accessibly after success
- Should retain user on current page when possible
- Acceptance: popup populated from profile-specific projects, valid selection changes active project, UI reflects change, errors recoverable

## Concepts
- project switching
- popup component
- session integration
- accessibility

## Files
- `/tmp/t_39a7202a_body.txt`

_Importance: 5 · Confidence: 1_
