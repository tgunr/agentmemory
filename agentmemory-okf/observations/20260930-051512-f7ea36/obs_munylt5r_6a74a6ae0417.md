---
type: file_edit
title: Add providerUsage flag to StatusBarSegments interface
description: Edit to appChrome.tsx introducing a required boolean field that callers must supply
resource: agentmemory://observation/obs_munylt5r_6a74a6ae0417
tags: ["TypeScript interface", "TSX component", "status bar segments", "LSP diagnostics", "required property error", "file_edit"]
timestamp: 2026-09-30T10:25:26.748047+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 5
confidence: 1
---
# Summary

A patch added the providerUsage boolean field to the StatusBarSegments interface to support a new status bar segment. Because the field is required, an existing object literal passed to it now fails TypeScript type checking until providerUsage is included. This needs a follow-up update to the constructing call site.

## Facts
- Added providerUsage: boolean to the StatusBarSegments interface in /Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx, inserted between latency and subagents.
- Patch succeeded and the file was modified, but LSP reports an error at line 358: the passed object lacks providerUsage and is missing the required property from StatusBarSegments.
- Linter was skipped because no linter is configured for .tsx files; the issue was caught by TypeScript/LSP diagnostics instead.

## Concepts
- TypeScript interface
- TSX component
- status bar segments
- LSP diagnostics
- required property error

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 5 · Confidence: 1_
