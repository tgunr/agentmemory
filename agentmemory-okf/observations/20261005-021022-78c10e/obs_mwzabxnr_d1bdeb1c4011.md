---
type: Error
title: skill_manage create failed: missing 'name' in frontmatter
description: Creating skill 'recover-broken-python-project' aborted due to invalid frontmatter
resource: agentmemory://observation/obs_mwzabxnr_d1bdeb1c4011
tags: ["skill frontmatter validation", "YAML frontmatter required fields", "error"]
timestamp: 2026-11-27T17:58:34.023428+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

The attempt to create a new skill 'recover-broken-python-project' under category software-development failed because the skill's YAML frontmatter omitted the required 'name' field. The fix is to add "name: recover-broken-python-project" to the frontmatter and retry the create operation. No skill was persisted since the batch was rolled back.

## Facts
- Tool: skill_manage, action: create, skill name: recover-broken-python-project
- Error: Frontmatter must include 'name' field
- Batch aborted, all touched skills rolled back; completed_before_failure: 0
- The YAML frontmatter in content had only description and category, but no name field
- Content captured recovery procedures for broken Python projects after APFS corruption and server crashes

## Concepts
- skill frontmatter validation
- YAML frontmatter required fields

_Importance: 4 · Confidence: 1_
