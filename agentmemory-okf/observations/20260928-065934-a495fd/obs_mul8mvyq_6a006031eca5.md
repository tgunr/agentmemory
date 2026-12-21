---
type: Error
title: Ambiguous skill name 'classify' rejected by skill_view
description: skill_view refused to guess between two colliding skill definitions
resource: agentmemory://observation/obs_mul8mvyq_6a006031eca5
tags: ["skill name resolution", "ambiguous skill names", "skill categorization path", "技能名称冲突解决", "error"]
timestamp: 2026-09-28T12:42:54.671487+00:00
source: agentmemory
session_id: 20260928_065934_a495fd
importance: 4
confidence: 1
---
# Summary

The skill_view tool was called with the bare name "classify" but found two identically named skills in different skill directories (local and external). Instead of guessing, the system returned an error requiring the caller to disambiguate by using a categorized relative path or renaming one of the skills.

## Facts
- skill_view with name "classify" returned success=false
- Error: "Ambiguous skill name 'classify': 2 skills match across your local skills dir and external_dirs. Refusing to guess — load one explicitly by its categorized path."
- Match 1: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/SKILL.md
- Hint: pass full relative path (e.g., 'category/skill-name') or rename one colliding skill for uniqueness

## Concepts
- skill name resolution
- ambiguous skill names
- skill categorization path
- 技能名称冲突解决

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/SKILL.md`

_Importance: 4 · Confidence: 1_
