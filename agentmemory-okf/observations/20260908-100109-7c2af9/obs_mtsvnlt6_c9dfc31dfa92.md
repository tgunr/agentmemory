---
type: Error
title: Skill creation failed: frontmatter missing description field
description: skill_manage create for agentmemory-hermes-integration
resource: agentmemory://observation/obs_mtsvnlt6_c9dfc31dfa92
tags: ["skill_manage", "skill frontmatter metadata", "AgentMemory integration", "Hermes Agent", "error"]
timestamp: 2026-09-08T16:22:00.175305+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 3
confidence: 1
---
# Summary

A skill_manage create operation for the skill 'agentmemory-hermes-integration' failed because the frontmatter lacked a valid 'description' field. The batch was aborted and rolled back, so no skills were created. The failure points to a frontmatter key casing/schema issue that needs correction before retrying.

## Facts
- skill_manage create for skill 'agentmemory-hermes-integration' failed with: "Frontmatter must include 'description' field."
- The batch was aborted and all touched skills rolled back; failed_index was 0 and completed_before_failure was 0.
- The supplied frontmatter used the key 'Description' instead of the required lowercase 'description'.
- The skill content included commands: hermes memory --view, hermes config get agentmemory.session-id, hermes session transfer, and hermes memory consolidate/compact.

## Concepts
- skill_manage
- skill frontmatter metadata
- AgentMemory integration
- Hermes Agent

_Importance: 3 · Confidence: 1_
