---
type: Search
title: Search for HermesConnection type imports in desktop source
description: Scoped search under apps/desktop/src with context=1 and limit=5
resource: agentmemory://observation/obs_muo89v42_a89ab91f94a8
tags: ["TypeScript type imports", "HermesConnection", "import type", "search_files", "search"]
timestamp: 2026-09-30T14:56:05.567408+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 2
confidence: 1
---
# Summary

A search was run to find TypeScript type imports of HermesConnection in the desktop app source. It returned 71 or more matches, but the output was truncated after two files, both showing type-only imports from the '@/global' module. This suggests HermesConnection is commonly referenced via type imports across desktop tests.

## Facts
- search_files used pattern "import type \{[^}]*HermesConnection" in /Users/davec/.hermes/hermes-agent/apps/desktop/src with output_mode content and context 1.
- total_count was 71 and reported as a lower bound; truncated was true.
- First match: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.test.ts line 4 imports type HermesConnection from '@/global'; line 5 imports type ProfileInfo from '@/types/hermes'.
- Second match: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-tiles-connection-scope.test.ts line 3 imports type HermesConnection from '@/global'.

## Concepts
- TypeScript type imports
- HermesConnection
- import type
- search_files

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-tiles-connection-scope.test.ts`

_Importance: 2 · Confidence: 1_
