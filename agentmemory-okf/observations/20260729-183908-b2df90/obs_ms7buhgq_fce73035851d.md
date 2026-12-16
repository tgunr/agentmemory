---
type: CommandRun
title: Search for profile references in projects.ts
description: grep command executed in desktop app directory
resource: agentmemory://observation/obs_ms7buhgq_fce73035851d
tags: ["state management", "TypeScript", "project store", "commandrun"]
timestamp: 2026-07-30T09:44:36.837380+00:00
source: agentmemory
session_id: 20260729_183908_b2df90
importance: 3
confidence: 1
---
# Summary

The user searched for occurrences of "profile" or "Profile" within the project store to identify relevant code locations. The search returned a specific return statement in src/store/projects.ts, suggesting where profile data is handled in the project state.

## Facts
- Command executed in ~/.hermes/hermes-agent/apps/desktop
- Found one matching line at line 330 of src/store/projects.ts
- Line content: "return { gateway, profile }"

## Concepts
- state management
- TypeScript
- project store

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 3 · Confidence: 1_
