---
type: Error
title: Skill creation failed: YAML frontmatter parse error
description: skill_manage create 'dxf-colorize' rolled back
resource: agentmemory://observation/obs_muix38qj_7c1471ac168a
tags: ["YAML frontmatter", "skill management", "skill creation", "error"]
timestamp: 2026-09-26T21:44:09.974199+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 4
confidence: 1
---
# Summary

A skill_manage create operation for the dxf-colorize skill failed because the YAML frontmatter contained an indentation error — the description line was indented with a leading space under name:, producing a YAML mapping parse error. The entire batch was aborted and all touched skills were rolled back, with zero skills completed before the failure.

## Facts
- Tool: skill_manage, action: create, skill name: dxf-colorize
- Error: YAML frontmatter parse error — mapping values are not allowed here
- Error location: line 3, column 13, at the description field in the frontmatter
- Batch aborted, all touched skills rolled back
- completed_before_failure: 0
- Likely cause: leading space before 'description' under 'name:' in YAML frontmatter

## Concepts
- YAML frontmatter
- skill management
- skill creation

## Files
- `skill: dxf-colorize`

_Importance: 4 · Confidence: 1_
