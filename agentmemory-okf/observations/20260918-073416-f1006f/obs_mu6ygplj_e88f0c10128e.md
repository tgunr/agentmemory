---
type: Error
title: Ambiguous skill name error
description: Attempting to view skill 'agentmemory-hermes-integration'
resource: agentmemory://observation/obs_mu6ygplj_e88f0c10128e
tags: ["skill collision", "namespace ambiguity", "agentmemory-hermes-integration", "error"]
timestamp: 2026-09-18T12:49:23.860568+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 4
confidence: 1
---
# Summary

An attempt to access the 'agentmemory-hermes-integration' skill failed because two files share the same name in different skill directories. The agent must specify the categorized path to distinguish between the local and autonomous-ai-agents versions.

## Facts
- The skill name 'agentmemory-hermes-integration' is ambiguous due to duplicate names in different directories.
- Match 1: /Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md
- Match 2: /Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md
- The tool requires the full relative path or a unique name to resolve the collision.

## Concepts
- skill collision
- namespace ambiguity
- agentmemory-hermes-integration

## Files
- `/Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`

_Importance: 4 · Confidence: 1_
