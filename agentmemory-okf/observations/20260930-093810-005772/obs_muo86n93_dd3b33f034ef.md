---
type: file_edit
title: Removed duplicate toggleSessionContext property in i18n types
description: Duplicate declaration in translation key type definitions
resource: agentmemory://observation/obs_muo86n93_dd3b33f034ef
tags: ["TypeScript type definitions", "i18n localization", "duplicate property cleanup", "file_edit"]
timestamp: 2026-09-30T14:53:35.412576+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 2
confidence: 1
---
# Summary

A patch removed a duplicated `toggleSessionContext: string` property declaration from the i18n translation key type definitions. This was likely introduced by a merge or code generation error, causing a redundant property in the TypeScript type.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts
- Removed duplicate `toggleSessionContext: string` line at ~line 4003
- The property appeared twice consecutively in the type definition

## Concepts
- TypeScript type definitions
- i18n localization
- duplicate property cleanup

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts`

_Importance: 2 · Confidence: 1_
