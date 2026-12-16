---
type: file_edit
title: Refactor moveSessionInto for multi-backend support
description: Improving session workspace movement logic and error handling
resource: agentmemory://observation/obs_mvwp0i8t_8c2b7fd8627f
tags: ["RPC fallback pattern", "Error prioritization", "Backend abstraction", "TypeScript", "file_edit"]
timestamp: 2026-10-31T17:46:34.199515+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 7
confidence: 1
---
# Summary

The `moveSessionInto` function was refactored to handle different backend architectures (local vs. canonical gateway). The new implementation iterates through multiple RPC verbs and uses a sophisticated error collection mechanism to ensure user-facing error messages are meaningful rather than generic "method not found" complaints.

## Facts
- Added support for a third backend mechanism: `session.mutate` via `mutateCanonical`.
- Implemented a tiered fallback strategy: `session.workspace.move` -> `session.cwd.set` -> `mutateCanonical`.
- Introduced `wireText` and `missingVerb` utilities to distinguish between "method not found" errors and genuine RPC refusals.
- Logic prioritizes real refusals (e.g., "session busy") over "unknown method" errors when reporting failures to the user.

## Concepts
- RPC fallback pattern
- Error prioritization
- Backend abstraction
- TypeScript

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/domain/projects.ts`

_Importance: 7 · Confidence: 1_
