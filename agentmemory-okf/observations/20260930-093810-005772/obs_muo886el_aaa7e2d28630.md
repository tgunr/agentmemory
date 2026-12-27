---
type: file_edit
title: Add $showAllProfiles import to session-context-rail test
description: Test file updated to reference new profile store atom
resource: agentmemory://observation/obs_muo886el_aaa7e2d28630
tags: ["profile store", "session context rail", "nanostores atom", "file_edit"]
timestamp: 2026-09-30T14:54:46.889937+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

The session-context-rail DOM test file was updated to import the additional $showAllProfiles atom from the profile store, indicating the test now exercises profile visibility/filtering behavior. This is a routine test-side change to support new functionality in the session context rail.

## Facts
- File edited: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.dom.test.tsx
- Import from @/store/profile expanded to include $showAllProfiles alongside $activeGatewayProfile
- Patch applied successfully; lint skipped for .tsx files

## Concepts
- profile store
- session context rail
- nanostores atom

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.dom.test.tsx`

_Importance: 3 · Confidence: 1_
