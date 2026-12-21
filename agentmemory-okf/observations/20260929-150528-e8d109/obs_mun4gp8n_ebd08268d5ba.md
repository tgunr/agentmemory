---
type: CommandRun
title: Patch failed on i18n English translations file
description: Attempted to add projectSwitcher block to en.ts
resource: agentmemory://observation/obs_mun4gp8n_ebd08268d5ba
tags: ["i18n", "patch", "TypeScript", "string matching", "commandrun"]
timestamp: 2026-09-29T20:21:39.907619+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

A patch command attempted to insert a projectSwitcher translation block into the English i18n file, but failed because the old_string context did not match the actual file content. The template literal function signatures in the old_string included explicit TypeScript type annotations while the actual file uses untyped parameters. The file may have been only partially read previously due to pagination.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Patch operation failed: old_string did not match file content
- Mismatch: old_string used typed params like (name: string) => but file uses untyped params like name =>
- Intended change: add projectSwitcher block with title, allProjects, newProject after prewarm entry
- Warning: file was last read with offset/limit pagination (partial view)

## Concepts
- i18n
- patch
- TypeScript
- string matching

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 4 · Confidence: 1_
