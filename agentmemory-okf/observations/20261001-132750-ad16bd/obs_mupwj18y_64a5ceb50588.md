---
type: CommandRun
title: Ambiguous skill name resolution failure
description: skill_view called with bare name 'hermes-workspace-context' matched two skills
resource: agentmemory://observation/obs_mupwj18y_64a5ceb50588
tags: ["skill name disambiguation", "Hermes skills", "categorized skill paths", "external_dirs", "commandrun"]
timestamp: 2026-10-01T19:02:50.382410+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

The skill_view tool was invoked with the bare name 'hermes-workspace-context', but the name resolved to two distinct skill SKILL.md files—one in the local ~/.hermes/skills directory and one in an external volumes directory. The system rejected the ambiguous call, returned both matching paths, and instructed the caller to use a categorized relative path or disambiguate by renaming one of the skills.

## Facts
- Skill name 'hermes-workspace-context' is ambiguous across local skills dir and external_dirs
- Match 1: /Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md
- System refuses to guess and requires explicit categorized path
- Hint: use full relative path (category/skill-name) or rename one colliding skill

## Concepts
- skill name disambiguation
- Hermes skills
- categorized skill paths
- external_dirs

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md`

_Importance: 5 · Confidence: 1_
