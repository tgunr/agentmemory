---
type: Search
title: Searched for bang/exclamation mark patterns in apps/desktop
description: search_files with pattern matching bang_shell, is_bang_command, parse_bang_command, or "!"
resource: agentmemory://observation/obs_muflyh59_545b7d412af3
tags: ["exclamation mark handling", "bang command", "markdown image syntax", "search"]
timestamp: 2026-09-24T14:09:13.289871+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 2
confidence: 1
---
# Summary

A file search was performed across apps/desktop for bang command and exclamation mark patterns. The search returned 35 matches across 5 files, revealing various uses of '!' including markdown image syntax detection, STT punctuation normalization, Electron keyboard accelerators, SSH config negation patterns, and a test case for undo functionality. No actual bang shell command parsing (is_bang_command, parse_bang_command) was found in the results.

## Facts
- Total matches found: 35
- Search path: apps/desktop
- Match format: path-grouped with line numbers and content
- artifact-utils.ts line 287: skips markdown link if preceded by '!' (image syntax handling)
- voice-stop-word.ts line 41-42: normalizes trailing punctuation including "!" from STT output
- quick-entry.ts line 78: '!' is included in Electron accelerator punctuation set
- ssh-config.ts line 32: patterns starting with '!' are skipped (negation patterns)
- use-composer-undo.test.tsx line 75: test appends '!' character to editor

## Concepts
- exclamation mark handling
- bang command
- markdown image syntax

## Files
- `apps/desktop/src/app/artifacts/artifact-utils.ts`
- `apps/desktop/src/lib/voice-stop-word.ts`
- `apps/desktop/electron/quick-entry.ts`
- `apps/desktop/electron/ssh-config.ts`
- `apps/desktop/src/app/chat/composer/hooks/use-composer-undo.test.tsx`

_Importance: 2 · Confidence: 1_
