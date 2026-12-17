---
type: file_edit
title: Update slash command unit tests
description: Adding /model command to desktop slash command test expectations
resource: agentmemory://observation/obs_mrxfktkg_f485bfddfaba
tags: ["unit testing", "slash commands", "TypeScript testing", "file_edit"]
timestamp: 2026-07-23T11:31:22.670228+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 4
confidence: 0.9
---
# Summary

The test suite for desktop slash commands was updated to include the newly implemented or existing '/model' command. This ensures that the filtering logic correctly includes the model switching command in the expected output.

## Facts
- Added '/model' command to the expected pairs in desktop-slash-commands.test.ts
- The '/model' command description includes logic for opening the picker or switching directly via <provider>/<model>

## Concepts
- unit testing
- slash commands
- TypeScript testing

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/desktop-slash-commands.test.ts`

_Importance: 4 · Confidence: 0.9_
