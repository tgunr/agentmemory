---
type: CommandRun
title: Skill creation failed due to YAML frontmatter parse error
description: skill_manage create operation for 'dxf-colorize' skill
resource: agentmemory://observation/obs_muix485l_f5fd37b2ae1e
tags: ["YAML frontmatter parsing", "skill management", "colon in YAML string values", "commandrun"]
timestamp: 2026-09-26T21:44:55.878958+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 5
confidence: 1
---
# Summary

An attempt to create the dxf-colorize skill via skill_manage failed because the YAML frontmatter's description field contained an unquoted colon (after 'UV print'), causing a YAML mapping parse error. The entire batch was aborted and rolled back, so no skill was created.

## Facts
- Skill name: dxf-colorize
- Action: create
- Result: success=false, batch aborted, all touched skills rolled back
- Error: YAML frontmatter parse error: mapping values are not allowed here
- Error location: line 3, column 57 in content
- Problematic text: description contains 'UV print: dxf-colorize' with an unquoted colon breaking YAML parsing
- completed_before_failure: 0
- failed_index: 0

## Concepts
- YAML frontmatter parsing
- skill management
- colon in YAML string values

## Files
- `skill: dxf-colorize`

_Importance: 5 · Confidence: 1_
