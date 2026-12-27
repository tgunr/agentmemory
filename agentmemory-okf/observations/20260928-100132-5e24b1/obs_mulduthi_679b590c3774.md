---
type: Error
title: Skill creation failed: missing YAML frontmatter
description: skill_manage post_tool_call hook
resource: agentmemory://observation/obs_mulduthi_679b590c3774
tags: ["skill management", "YAML frontmatter", "SKILL.md", "CAD pattern classification", "error"]
timestamp: 2026-09-28T15:09:02.787210+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 4
confidence: 1
---
# Summary

The skill_manage tool attempted to create a new skill named 'cad-pattern-classifier' for batch classifying vector CAD drawings (DXF artwork, ornaments, profiles, toolpaths) with non-destructive digests and optional colorized previews. The creation failed because SKILL.md must start with YAML frontmatter (---). The entire batch was aborted and all touched skills were rolled back.

## Facts
- Skill name: cad-pattern-classifier
- Action: create
- Error: SKILL.md must start with YAML frontmatter (---)
- Batch aborted, all touched skills rolled back
- failed_index: 0, completed_before_failure: 0
- Skill purpose: Classify vector CAD drawings in batch: DXF artwork, ornaments, profiles, toolpaths; non-destructive digests + optional colorized previews

## Concepts
- skill management
- YAML frontmatter
- SKILL.md
- CAD pattern classification

## Files
- `SKILL.md`

_Importance: 4 · Confidence: 1_
