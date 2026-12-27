---
type: CommandRun
title: Read task spec for gateway/profile/project context interface
description: cat /tmp/t_d7ec1037_body.txt returned task requirements
resource: agentmemory://observation/obs_muo2prgg_ce294abeb4eb
tags: ["session state management", "context provider interface", "gateway profile project", "UI state interface", "acceptance criteria", "commandrun"]
timestamp: 2026-09-30T12:20:29.628981+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

A terminal command read a task specification file describing implementation work to build a reusable context interface for active gateway, profile, and project values. The spec defines acceptance criteria around reading context values, safely updating project state, and gracefully handling missing, loading, or error states.

## Facts
- Command: cat /tmp/t_d7ec1037_body.txt
- Exit code: 0, no error
- Task requires inspecting session state, routing, and gateway APIs for canonical source of active gateway, profile, and project
- Must add or adapt reusable data interface exposing these values to UI components
- Interface must support changing active project for current profile
- Must preserve existing behavior when values are unavailable; handle loading and error states without crashing
- Acceptance criteria: UI reads all three context values; valid project updates canonical session/project state; invalid/unavailable projects rejected safely

## Concepts
- session state management
- context provider interface
- gateway profile project
- UI state interface
- acceptance criteria

## Files
- `/tmp/t_d7ec1037_body.txt`

_Importance: 5 · Confidence: 1_
