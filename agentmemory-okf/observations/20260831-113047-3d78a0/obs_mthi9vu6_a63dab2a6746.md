---
type: file_edit
title: Patched hermes-secrets skill SKILL.md with dual-storage API key preference
description: skill_manage action=patch on skill 'hermes-secrets'
resource: agentmemory://observation/obs_mthi9vu6_a63dab2a6746
tags: ["skill_manage", "API key storage", "dual storage", "~/.hermes/.env", "Apple Notes", "osascript", "SKILL.md patch", "file_edit"]
timestamp: 2026-08-31T17:21:57.099523+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

The skill_manage tool patched the hermes-secrets skill's SKILL.md to document a dual-storage preference for API keys: when a user provides a new key, it should be saved both locally in ~/.hermes/.env and in an Apple Notes note called "AI/API Keys", with an osascript snippet provided for note creation. This changes how new API keys are persisted across two storage locations on a single-user Mac.

## Facts
- Patched SKILL.md in skill 'hermes-secrets' with 1 replacement
- Added dual-storage preference: new API keys stored in both ~/.hermes/.env and Apple Notes note named "AI/API Keys"
- Apple Notes note created 2026-08, holds KEY=*** lines
- Includes osascript command to create the Notes note with HTML body
- Original text stated local reading is fine; masking only required for shared remote

## Concepts
- skill_manage
- API key storage
- dual storage
- ~/.hermes/.env
- Apple Notes
- osascript
- SKILL.md patch

## Files
- `skills/hermes-secrets/SKILL.md`

_Importance: 5 · Confidence: 1_
