---
type: file_edit
title: Update slash command test suite
description: Removing /model from hidden desktop slash suggestion tests
resource: agentmemory://observation/obs_mrxfkjgm_4d9780f890f7
tags: ["unit testing", "slash commands", "TypeScript testing", "file_edit"]
timestamp: 2026-07-23T11:31:09.571403+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 4
confidence: 0.9
---
# Summary

Updated the unit tests for desktop slash commands to remove the '/model' command from the list of commands that are hidden from suggestions. This likely reflects a change in the visibility of the model command.

## Facts
- Removed the expectation that '/model' is hidden from desktop slash suggestions.
- The test specifically covers commands that should NOT appear in suggestions (terminal, messaging, dedicated-UI).

## Concepts
- unit testing
- slash commands
- TypeScript testing

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/desktop-slash-commands.test.ts`

_Importance: 4 · Confidence: 0.9_
