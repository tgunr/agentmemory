---
type: Error
title: Ambiguous skill name conflict
description: skill_view failed for 'rare/session-transfer'
resource: agentmemory://observation/obs_muqlayj6_3a7708f8527c
tags: ["skill ambiguity", "namespace collision", "skill management", "error"]
timestamp: 2026-10-02T06:36:24.016908+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 4
confidence: 1
---
# Summary

Attempting to view the 'rare/session-transfer' skill failed because the name is not unique across local and external skill directories. The user must provide a more specific path to distinguish between the profile-specific skill and the hermes-knowledge skill.

## Facts
- The skill name 'rare/session-transfer' matches two different locations.
- Match 1: /Users/davec/.hermes/profiles/cc/skills/rare/session-transfer/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/rare/session-transfer/SKILL.md
- The system requires an explicit path to resolve the ambiguity.

## Concepts
- skill ambiguity
- namespace collision
- skill management

## Files
- `/Users/davec/.hermes/profiles/cc/skills/rare/session-transfer/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/rare/session-transfer/SKILL.md`

_Importance: 4 · Confidence: 1_
