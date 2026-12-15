---
type: FileRead
title: Read PA setup documentation
description: Reviewing references/where-answers-go.md
resource: agentmemory://observation/obs_mxojfcvz_6a4a7b2bc1f8
tags: ["personal assistant setup", "data persistence protocol", "memory management", "PA profile records", "fileread"]
timestamp: 2026-12-15T10:07:24.671230+00:00
source: agentmemory
session_id: local-184d5dddc0b4e340f3bafa84b3a5301eb01e55587dfaebfcb62d4038494ca417
importance: 7
confidence: 1
---
# Summary

The agent retrieved the documentation governing how personal assistant setup information is categorized and stored. This defines the protocol for distinguishing between temporary ledger records and permanent file-based storage (USER.md, SOUL.md, manual).

## Facts
- Setup 'record' and 'propose' save interview progress only; file writes require explicit user 'apply' via /pa setup review.
- Compact facts (name, timezone, etc.) go to USER.md via native memory.
- Persona and tone go to the Personal Assistant section of SOUL.md.
- Travel profiles and SOPs go to a manual skill or operating manual.
- Quiet hours and automation preferences go to pa_preferences.
- Real project rules go to the context file loaded by Hermes.
- The 'pa(operation="profile", ...)' command manages the ledger without direct file writes.

## Concepts
- personal assistant setup
- data persistence protocol
- memory management
- PA profile records

## Files
- `references/where-answers-go.md`

_Importance: 7 · Confidence: 1_
