---
type: file_edit
title: Make parent_id optional in Hermes types
description: Updating hermes.ts type definition
resource: agentmemory://observation/obs_mwvbkg4d_d14efd7e3954
tags: ["TypeScript optional properties", "Type definitions", "file_edit"]
timestamp: 2026-11-24T23:22:06.109117+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 5
confidence: 0.9
---
# Summary

The agent patched the Hermes type definitions to make the `parent_id` field optional. This allows for entities that do not have a parent structure.

## Facts
- Changed `parent_id: null | string` to `parent_id?: null | string`
- Modified file: /Users/davec/.hermes/hermes-agent/apps/desktop/src/types/hermes.ts

## Concepts
- TypeScript optional properties
- Type definitions

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/types/hermes.ts`

_Importance: 5 · Confidence: 0.9_
