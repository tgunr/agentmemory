---
type: file_edit
title: Added HermesConnection type import to test file
description: session-context-rail.dom.test.tsx
resource: agentmemory://observation/obs_muo89xkr_ce942bd3b43c
tags: ["TypeScript type import", "HermesConnection type", "LSP diagnostics", "file_edit"]
timestamp: 2026-09-30T14:56:08.760574+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

A patch added a type-only import for HermesConnection from '@/global' to a test file. The edit succeeded but introduced a TypeScript error where an object literal does not satisfy the full HermesConnection type, missing several required properties.

## Facts
- Added `import type { HermesConnection } from '@/global'` to /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.dom.test.tsx
- LSP diagnostic ERROR at line 62 col 3: object literal missing HermesConnection properties nativeOverlayWidth, token, wsUrl, logs, windowButtonPosition (typescript 2739)
- Lint was skipped because no linter exists for .tsx files

## Concepts
- TypeScript type import
- HermesConnection type
- LSP diagnostics

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.dom.test.tsx`

_Importance: 5 · Confidence: 1_
