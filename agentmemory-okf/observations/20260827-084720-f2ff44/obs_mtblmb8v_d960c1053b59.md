---
type: Error
title: skill_manage patch refused: read-before-write required
description: hermes-gateway-platforms SKILL.md patch blocked
resource: agentmemory://observation/obs_mtblmb8v_d960c1053b59
tags: ["skill_manage", "read-before-write", "SKILL.md frontmatter", "hermes-gateway-platforms", "error"]
timestamp: 2026-08-27T14:08:58.732594+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

The skill_manage tool rejected a patch to the hermes-gateway-platforms skill because the current SKILL.md file content had not been read first. The system enforces a read-before-write policy, requiring the agent to call skill_view to load the current content before retrying the write. The attempted patch would have expanded the skill's YAML frontmatter with version, author, license, hermes tags, and related_skills fields.

## Facts
- Tool: skill_manage, action: patch, name: hermes-gateway-platforms
- Error: Refusing background curator patch; current SKILL.md content not loaded in this review turn
- Required: call skill_view(name) for SKILL.md, then retry write using returned content
- _read_before_write_required: true
- Intended change: expand YAML frontmatter to add version, author, license, hermes tags, related_skills

## Concepts
- skill_manage
- read-before-write
- SKILL.md frontmatter
- hermes-gateway-platforms

## Files
- `hermes-gateway-platforms/SKILL.md`

_Importance: 5 · Confidence: 1_
