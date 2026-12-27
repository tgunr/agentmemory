---
type: file_edit
title: Replace session store imports with HermesConnection type in DOM test
description: Patch to session-context-rail.dom.test.tsx introduced TypeScript diagnostics
resource: agentmemory://observation/obs_muo89qeb_f5ebbff4300d
tags: ["TypeScript type-only import", "LSP diagnostics", "DOM test", "module resolution", "file_edit"]
timestamp: 2026-09-30T14:55:59.455907+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

A patch swapped the test's session store imports for a type-only HermesConnection import, but the target module does not export that name and the removed store symbols are still referenced elsewhere in the file. This leaves the test with unresolved TypeScript errors, so the import change is likely incorrect or incomplete.

## Facts
- Edit changed the import line from importing $connection and $gatewayState from '@/store/session' to a type-only import of HermesConnection from '@/types/hermes'.
- Modified file: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.dom.test.tsx
- LSP diagnostics report Module '@/types/hermes' has no exported member 'HermesConnection' with error code 2305.
- Diagnostics also report Cannot find name '$connection' at lines 26:3, 73:5, 86:5, and 98:5, and Cannot find name '$gatewayState' at line 27:3.
- Lint was skipped because no linter is configured for .tsx files.

## Concepts
- TypeScript type-only import
- LSP diagnostics
- DOM test
- module resolution

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.dom.test.tsx`

_Importance: 5 · Confidence: 1_
