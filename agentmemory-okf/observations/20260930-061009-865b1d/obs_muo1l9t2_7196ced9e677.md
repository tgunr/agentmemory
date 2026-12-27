---
type: FileRead
title: Task description: context values data interface
description: Issue body describing gateway/profile/project context work
resource: agentmemory://observation/obs_muo1l9t2_7196ced9e677
tags: ["session state", "routing", "gateway API", "project context", "data interface", "fileread"]
timestamp: 2026-09-30T11:49:00.496654+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

The read file holds the task specification for building a reusable context data interface over the app's session, routing, and gateway APIs. It defines the canonical-source discovery, value exposure, project switching, and safe handling of missing or invalid values.

## Facts
- File /tmp/t_d7ec1037_body.txt contains a single-line task description (593 bytes).
- Task requires inspecting session state, routing, and gateway APIs to identify the canonical source for active gateway, profile, and project.
- Requires adding or adapting a reusable data interface exposing active gateway, profile, and project to UI components.
- Interface must support changing the active project for the current profile.
- Must preserve existing behavior when any value is unavailable and handle loading and error states without crashing.
- Acceptance: UI reads all three context values; selecting a valid project updates canonical session/project state; invalid or unavailable projects are rejected safely.

## Concepts
- session state
- routing
- gateway API
- project context
- data interface

## Files
- `/tmp/t_d7ec1037_body.txt`

_Importance: 5 · Confidence: 1_
