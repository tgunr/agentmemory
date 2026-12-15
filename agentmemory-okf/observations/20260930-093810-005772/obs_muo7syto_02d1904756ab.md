---
type: Search
title: Search for responsiveness and density patterns in store
description: Searching /src/store for media query and compact layout references
resource: agentmemory://observation/obs_muo7syto_02d1904756ab
tags: ["responsive design", "UI density", "state management", "compact mode", "search"]
timestamp: 2026-09-30T14:42:57.226163+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 4
confidence: 1
---
# Summary

The search was performed to identify how layout density and responsiveness (compact vs. wide) are managed within the application state. Initial results suggest density is handled via a $sessionListDensity store and impacts how preview artifacts are displayed.

## Facts
- Search pattern matched 196+ instances of "matchMedia", "$narrow", "isNarrow", or "compact"
- preview-status.ts mentions compact links in the composer status stack
- session-list-density.test.ts confirms a $sessionListDensity store value defaults to 'compact'

## Concepts
- responsive design
- UI density
- state management
- compact mode

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/preview-status.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-list-density.test.ts`

_Importance: 4 · Confidence: 1_
