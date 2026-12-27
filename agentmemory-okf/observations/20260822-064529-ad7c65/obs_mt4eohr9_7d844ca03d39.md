---
type: CommandRun
title: Viewed slash handler fuzzy matching code
description: ui-tui/src/app/createSlashHandler.ts lines 80-105
resource: agentmemory://observation/obs_mt4eohr9_7d844ca03d39
tags: ["slash command handler", "fuzzy matching", "command dispatch", "ambiguity handling", "commandrun"]
timestamp: 2026-08-22T13:20:19.938212+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 3
confidence: 1
---
# Summary

The snippet shows fallback resolution for slash command aliases: it scores candidates, selects the best-scoring canonical command, auto-dispatches a unique close match, and reports ambiguity when several candidates tie. The following handleDispatch function then processes the validated command.dispatch payload.

## Facts
- Slash aliases are scored against the needle, keeping entries with score less than 3
- The best score is selected with Math.min over all scored entries
- Matching canonical commands are deduplicated before comparison
- A single unique match differing case-insensitively from the needle is dispatched with the original argument tail
- Multiple matches produce an ambiguous command message listing up to six commands and return true
- handleDispatch follows this block and validates command.dispatch responses

## Concepts
- slash command handler
- fuzzy matching
- command dispatch
- ambiguity handling

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts`

_Importance: 3 · Confidence: 1_
