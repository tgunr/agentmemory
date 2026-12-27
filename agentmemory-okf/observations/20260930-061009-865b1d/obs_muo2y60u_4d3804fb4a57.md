---
type: FileRead
title: Read task requirements for session/project context interface
description: Read from /tmp/t_d7ec1037_body.txt via post_tool_call hook
resource: agentmemory://observation/obs_muo2y60u_4d3804fb4a57
tags: ["session state management", "gateway API", "reusable data interface", "project context switching", "loading and error states", "fileread"]
timestamp: 2026-09-30T12:27:01.756132+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

Read a task specification file describing work to add or adapt a reusable data interface exposing active gateway, profile, and project context to UI components. The task requires safe handling of missing values, loading states, and errors, plus the ability to change the active project while preserving existing behavior.

## Facts
- File path: /tmp/t_d7ec1037_body.txt
- Task: inspect application session state, routing, and gateway APIs to find canonical source for active gateway, profile, and project
- Add or adapt reusable data interface exposing these values to UI components
- Interface must support changing active project for current profile
- Must preserve existing behavior when values unavailable; handle loading and error states without crashing
- Acceptance criteria: UI reads all three context values; valid project updates canonical session/project state; invalid/unavailable projects rejected safely

## Concepts
- session state management
- gateway API
- reusable data interface
- project context switching
- loading and error states

## Files
- `/tmp/t_d7ec1037_body.txt`

_Importance: 3 · Confidence: 1_
