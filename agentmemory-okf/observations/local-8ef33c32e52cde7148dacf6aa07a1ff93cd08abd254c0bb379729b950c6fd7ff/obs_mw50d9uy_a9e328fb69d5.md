---
type: Error
title: Skill create rejected: description exceeds 60-char index limit
description: skill_manage create operation for pve-post-boot-check (devops) aborted
resource: agentmemory://observation/obs_mw50d9uy_a9e328fb69d5
tags: ["skill_manage", "skill description length validation", "skill index", "error"]
timestamp: 2026-11-06T13:26:35.047588+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 3
confidence: 1
---
# Summary

The skill_manage tool rejected a create operation for the pve-post-boot-check devops skill because its description field was 67 characters, exceeding the 60-character limit for the skill index. The entire batch was aborted and rolled back with zero skills completed. The error specifies descriptions must be one sentence starting with the trigger, end with a period, not repeat the category name, and details must be moved to the skill body.

## Facts
- Skill name: pve-post-boot-check
- Category: devops
- Description was 67 chars; skill index limit is 60 chars
- Error: operations[0] (create on pve-post-boot-check) failed
- Batch aborted, all touched skills rolled back, completed_before_failure: 0
- Description requirements: one sentence, trigger first, ends with period, no repeating category name
- Detail must be moved into the skill body instead

## Concepts
- skill_manage
- skill description length validation
- skill index

_Importance: 3 · Confidence: 1_
