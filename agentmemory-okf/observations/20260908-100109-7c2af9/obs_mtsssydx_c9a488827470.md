---
type: Observation
title: Skill creation failed due to missing lowercase 'name' frontmatter field
description: skill_manage create operation on 'skills_list'
resource: agentmemory://observation/obs_mtsssydx_c9a488827470
tags: ["skill management", "YAML frontmatter", "skill_manage", "observation"]
timestamp: 2026-09-08T15:02:10.960766+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 3
confidence: 1
---
# Summary

A skill_manage create operation attempted to register a 'skills_list' skill documenting local model providers, but failed because the YAML frontmatter used a capitalized 'Name:' key instead of the required lowercase 'name:' field. The entire batch was aborted with all changes rolled back, so no skills were created.

## Facts
- skill_manage create operation for skill 'skills_list' failed with error: Frontmatter must include 'name' field
- Batch was aborted and all touched skills were rolled back; failed_index: 0, completed_before_failure: 0
- Frontmatter used capitalized 'Name:' instead of required lowercase 'name:' field
- Skill content describes local model providers (Ollama, llama.cpp, custom servers) and models accessible via /tq8,/tq14,/tq27

## Concepts
- skill management
- YAML frontmatter
- skill_manage

_Importance: 3 · Confidence: 1_
