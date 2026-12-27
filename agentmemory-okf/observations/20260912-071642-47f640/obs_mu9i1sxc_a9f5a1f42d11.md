---
type: FileRead
title: Read contribution type definitions
description: Core contribution primitives in apps/desktop/src/contrib/types.ts
resource: agentmemory://observation/obs_mu9i1sxc_a9f5a1f42d11
tags: ["contribution registry", "plugin provenance", "workspace mode", "React component contribution", "fileread"]
timestamp: 2026-09-20T07:33:13.005756+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

This file defines the uniform contribution primitive used by surfaces, bars, and pane hosts. It also documents provenance-based precedence and workspace mode behavior. The read establishes the available contribution fields and their semantics for downstream implementation.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/contrib/types.ts
- Defines ContributionSource as 'core' or a plugin/extension id string
- Defines WorkspaceMode as 'sessions' or 'bots'
- Defines Contribution interface with id, area, source, title, order, when, enabled, render, and data fields
- Contribution.when is evaluated when an area snapshot is rebuilt, not reactively

## Concepts
- contribution registry
- plugin provenance
- workspace mode
- React component contribution

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/contrib/types.ts`

_Importance: 3 · Confidence: 1_
