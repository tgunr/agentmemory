---
type: file_edit
title: Update CanonicalOperation type definition
description: Adding 'workspace' to CanonicalOperation union type
resource: agentmemory://observation/obs_mvwp0i7e_bbd24d0246bb
tags: ["TypeScript Union Types", "CanonicalOperation", "file_edit"]
timestamp: 2026-10-31T17:46:34.145268+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 5
confidence: 0.9
---
# Summary

The CanonicalOperation type was updated to include 'workspace' as a valid operation type. This change expands the set of supported operations within the slash command session controls.

## Facts
- Added 'workspace' to the CanonicalOperation type in canonicalSessionControls.ts
- CanonicalOperation is a union of strings representing valid operations

## Concepts
- TypeScript Union Types
- CanonicalOperation

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/canonicalSessionControls.ts`

_Importance: 5 · Confidence: 0.9_
