---
type: Search
title: Skill directory structure exploration
description: Verified skill names and inspected affinity-workflows and agentmemory-hermes-integration skill folders
resource: agentmemory://observation/obs_mu73p1yx_7b27aac5341b
tags: ["skill directory structure", "SKILL.md manifest files", "~/.hermes/skills", "search"]
timestamp: 2026-09-18T15:15:51.222285+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 2
confidence: 1
---
# Summary

Explored the ~/.hermes/skills directory to verify no duplicate skill names exist and to inspect the structure of two specific skills: affinity-workflows and agentmemory-hermes-integration. Both skills exist but agentmemory-hermes-integration is nested under autonomous-ai-agents/ rather than at the top level of skills.

## Facts
- grep found 0 duplicate skill names across SKILL.md files in ~/.hermes/skills
- ~/.hermes/skills/creative/affinity-workflows/ contains: references, SKILL.md
- ~/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/ contains: references, scripts, SKILL.md
- ~/.hermes/skills/agentmemory-hermes-integration does not exist (path is nested under autonomous-ai-agents/)

## Concepts
- skill directory structure
- SKILL.md manifest files
- ~/.hermes/skills

## Files
- `~/.hermes/skills/creative/affinity-workflows/SKILL.md`
- `~/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`

_Importance: 2 · Confidence: 1_
