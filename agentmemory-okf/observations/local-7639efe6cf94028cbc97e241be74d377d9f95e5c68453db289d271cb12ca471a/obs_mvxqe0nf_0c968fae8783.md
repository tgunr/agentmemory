---
type: CommandRun
title: Search for project property usage
description: Searching for 'isNoProject' in projects.ts
resource: agentmemory://observation/obs_mvxqe0nf_0c968fae8783
tags: ["state management", "conditional logic", "TypeScript", "commandrun"]
timestamp: 2026-11-01T11:12:50.376502+00:00
source: agentmemory
session_id: local-7639efe6cf94028cbc97e241be74d377d9f95e5c68453db289d271cb12ca471a
importance: 3
confidence: 0.9
---
# Summary

The user searched for references to 'isNoProject' and 'Home' labels within the project store. The grep command identified a specific conditional check involving 'isNoProject' in the desktop application's project state management.

## Facts
- Found 'isNoProject' property usage at line 251 of ~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts
- Code snippet: 'if (project.isAuto || project.isNoProject) {'

## Concepts
- state management
- conditional logic
- TypeScript

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 3 · Confidence: 0.9_
