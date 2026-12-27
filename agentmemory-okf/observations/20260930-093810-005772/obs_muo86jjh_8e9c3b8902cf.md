---
type: Error
title: Duplicate identifier introduced by patch in i18n types
description: Rename of toggleProject to toggleSessionContext created a duplicate
resource: agentmemory://observation/obs_muo86jjh_8e9c3b8902cf
tags: ["TypeScript duplicate identifier error", "i18n type definitions", "error"]
timestamp: 2026-09-30T14:53:30.602727+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 6
confidence: 1
---
# Summary

A rename patch intended to change toggleProject to toggleSessionContext instead created a duplicate because toggleSessionContext was already declared immediately below. The duplicate identifier must be removed to restore TypeScript compilation.

## Facts
- File modified: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts
- Patch replaced "toggleProject: string" with "toggleSessionContext: string"
- "toggleSessionContext: string" already existed on the next line, creating a duplicate identifier
- LSP reported ERROR [4002:7] and [4003:7] Duplicate identifier 'toggleSessionContext' [2300]

## Concepts
- TypeScript duplicate identifier error
- i18n type definitions

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts`

_Importance: 6 · Confidence: 1_
