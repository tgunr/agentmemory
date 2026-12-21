---
type: CommandRun
title: Grep search for context length fields in source
description: Searched src directory for contextLength, context_length, ctxTotal, contextWindow patterns
resource: agentmemory://observation/obs_mvw8c0dw_b0c2f5c7c3c8
tags: ["context window", "context length", "test fixtures", "commandrun"]
timestamp: 2026-10-31T09:59:37.457330+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 3
confidence: 1
---
# Summary

A grep search for context window related field names found context_length: 128000 only in test fixture files, not in production source code. This suggests context window configuration may be defined elsewhere or not yet wired into the main source files.

## Facts
- Searched src directory for contextLength, context_length, ctxTotal, contextWindow patterns in .ts/.tsx files
- Found context_length: 128000 in three test files under src/__tests__/
- Files matched: canonicalSlashCommands.test.ts (line 73), createGatewayEventHandler.usage.test.ts (lines 38, 86), canonicalUsageTotals.test.ts (line 11)
- All matches are test fixture/expectation values, no production source code matches found
- Working directory: /Users/davec/.hermes/hermes-agent/ui-tui

## Concepts
- context window
- context length
- test fixtures

## Files
- `src/__tests__/canonicalSlashCommands.test.ts`
- `src/__tests__/createGatewayEventHandler.usage.test.ts`
- `src/__tests__/canonicalUsageTotals.test.ts`

_Importance: 3 · Confidence: 1_
