---
type: Error
title: Skill creation failed: invalid YAML frontmatter in dxf-colorize
description: skill_manage create operation aborted due to YAML parse error
resource: agentmemory://observation/obs_muix2zr3_6e8d7c5ac0d7
tags: ["YAML frontmatter", "skill management", "skill creation", "error"]
timestamp: 2026-09-26T21:43:58.332792+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 5
confidence: 1
---
# Summary

An attempt to create the "dxf-colorize" skill via skill_manage failed because the YAML frontmatter contained invalid syntax. The description line was indented with a leading space, causing a "mapping values are not allowed here" parse error at line 3, column 13. The entire batch was aborted and all touched skills were rolled back.

## Facts
- Tool: skill_manage, action: create, skill name: dxf-colorize
- Error: YAML frontmatter parse error - mapping values are not allowed here at line 3, column 13
- Cause: description field line had leading whitespace, making it invalid YAML sibling to name field
- Result: success=false, failed_index=0, completed_before_failure=0, batch aborted and rolled back

## Concepts
- YAML frontmatter
- skill management
- skill creation

_Importance: 5 · Confidence: 1_
