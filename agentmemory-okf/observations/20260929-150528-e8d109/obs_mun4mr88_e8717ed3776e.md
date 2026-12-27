---
type: CommandRun
title: Attempted edit to i18n/en.ts failed: old block not found
description: Python script tried to replace projectSwitcher block and add status block in English translation file
resource: agentmemory://observation/obs_mun4mr88_e8717ed3776e
tags: ["i18n translation file editing", "TypeScript locale strings", "find-and-replace script", "commandrun"]
timestamp: 2026-09-29T20:26:22.421858+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

A Python script attempted to modify the English i18n file by replacing a block containing projectSwitcher and an unread function with a new block that wraps unread under a status key. The exact old text was not found, so no changes were written. The surrounding context shows unread exists after projectSwitcher but with additional content (needsInput, working) between them that the script did not account for.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Command: python3 heredoc script reading and writing en.ts
- Goal: replace projectSwitcher block and insert status.unread function after it
- Result: "old not found" — replacement not performed
- Found projectSwitcher at index 154666 followed by title, allProjects, newProject, then three newlines, then unread, needsInput, working (truncated)
- Exit code: 0, no error

## Concepts
- i18n translation file editing
- TypeScript locale strings
- find-and-replace script

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 4 · Confidence: 1_
