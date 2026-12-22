---
type: Error
title: Ambiguous skill name collision in skill_view
description: skill_view refused to load 'agentmemory-hermes-integration' due to two matching skills
resource: agentmemory://observation/obs_mu72wblu_d5ef4cc0322e
tags: ["skill name collision", "hermes skills directory", "ambiguous skill resolution", "categorized skill path", "error"]
timestamp: 2026-09-18T14:53:30.687142+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 4
confidence: 1
---
# Summary

The skill_view tool was called with a bare skill name that matched two different skill directories under /Users/davec/.hermes/skills/. Because the name is ambiguous across local and external skill directories, the tool refused to guess and returned an error with both matching paths and a hint to use a categorized relative path instead.

## Facts
- Tool: skill_view with input name "agentmemory-hermes-integration"
- Error: "Ambiguous skill name 'agentmemory-hermes-integration': 2 skills match across your local skills dir and external_dirs. Refusing to guess — load one explicitly by its categorized path."
- Match 1: /Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md
- Match 2: /Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md
- Hint: Pass full relative path (e.g., 'category/skill-name') or rename one colliding skill for uniqueness

## Concepts
- skill name collision
- hermes skills directory
- ambiguous skill resolution
- categorized skill path

## Files
- `/Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`

_Importance: 4 · Confidence: 1_
