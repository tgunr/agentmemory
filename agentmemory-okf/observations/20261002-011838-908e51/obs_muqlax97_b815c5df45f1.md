---
type: Error
title: Ambiguous skill name 'session-transfer'
description: Failed skill_view due to duplicate skill identifiers
resource: agentmemory://observation/obs_muqlax97_b815c5df45f1
tags: ["skill resolution", "namespace collision", "skill pathing", "error"]
timestamp: 2026-10-02T06:36:22.361121+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 5
confidence: 1
---
# Summary

Attempting to view the 'session-transfer' skill failed because the identifier is not unique across the local and external skill directories. The system refused to guess which version to load to prevent ambiguity. This requires providing a categorized path instead of just the skill name.

## Facts
- The skill name 'session-transfer' matches two distinct locations
- Match 1: /Users/davec/.hermes/profiles/cc/skills/rare/session-transfer/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/rare/session-transfer/SKILL.md
- Resolution requires using the full relative path or renaming one skill

## Concepts
- skill resolution
- namespace collision
- skill pathing

## Files
- `/Users/davec/.hermes/profiles/cc/skills/rare/session-transfer/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/rare/session-transfer/SKILL.md`

_Importance: 5 · Confidence: 1_
