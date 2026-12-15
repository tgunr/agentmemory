---
type: Search
title: Search for projectNameForCwd usage
description: Searching the desktop src directory for project name resolution logic
resource: agentmemory://observation/obs_msaj25iz_841bc58531e3
tags: ["project name resolution", "cwd-leaf label", "backend synchronization", "auto-projects", "search"]
timestamp: 2026-08-01T15:29:50.419395+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 5
confidence: 1
---
# Summary

The search identified the implementation and test suite for projectNameForCwd. This function is critical for mapping file system paths to project names, ensuring consistency between the desktop client and backend session identifiers.

## Facts
- projectNameForCwd is implemented in /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts
- The function returns null | string and resolves a project name from a directory path (cwd)
- It handles 'auto-projects' and 'Home bucket' scenarios where no human name exists, defaulting to the cwd-leaf label
- The logic is designed to match backend `_project_info_for_cwd` behavior
- Tests for this function are located in /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.test.ts

## Concepts
- project name resolution
- cwd-leaf label
- backend synchronization
- auto-projects

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.test.ts`

_Importance: 5 · Confidence: 1_
